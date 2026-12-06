# Azure Virtual Network (VNet)

## Phạm vi

- Một VNet nằm trong **một subscription** cụ thể.
- Một VNet nằm trong **một region** cụ thể.
- VNet **không thể trải trên nhiều subscription hay nhiều region**.

## Dải địa chỉ IP

- Một VNet gồm **một hoặc nhiều dải IP** (address space).
- Thường dùng dải private theo [RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918), nhưng không bắt buộc.

## Subnet

- Address space được chia thành các **subnet**.
- Subnet nhỏ nhất là **/29**, cho **3 IP dùng được**.
- Subnet thuộc phạm vi region và **trải trên các Availability Zone**.

## Các tuỳ chọn khi tạo subnet mới

> Tổng hợp từ các mục trên Azure Portal khi bấm **+ Subnet** trong VNet. Tất cả các tuỳ chọn dưới đây đều **miễn phí**, chỉ tài nguyên đặt trong subnet mới tính tiền.

### Subnet `default`

- Portal **tự tạo** subnet tên `default` (thường là `10.0.0.0/24`) khi tạo VNet. Đây là subnet bình thường, không có gì đặc biệt.
- `/24` có 256 địa chỉ − 5 địa chỉ Azure giữ lại = **251 IP dùng được** (cột *Available IPs*).
- **Không đổi tên subnet được.** Muốn tên rõ nghĩa (`snet-web`, `snet-app`, ...) thì tạo subnet mới, rồi xoá `default` khi bên trong chưa có tài nguyên.

Các cột trong danh sách Subnets:

| Cột | Ý nghĩa |
| --- | --- |
| IPv4 / IPv6 | Dải địa chỉ của subnet |
| Available IPs | Số IP còn dùng được |
| Delegated to | Dịch vụ được giao subnet (xem *Subnet Delegation*) |
| Security group | NSG gắn vào subnet |
| Route table | UDR gắn vào subnet |

### Private subnet

Tuỳ chọn **"Enable private subnet (no default outbound access)"**.

| | Subnet thường | Private subnet |
| --- | --- | --- |
| VM không có Public IP ra Internet | Được, qua *default outbound access* (IP ngẫu nhiên, không cố định) | **Không được** |
| Cách cấp outbound | Không cần làm gì | Cấu hình rõ: **NAT Gateway** (khuyến nghị), Public IP trên VM, LB outbound rule, Azure Firewall |
| Traffic nội bộ, peering, VPN, inbound | Bình thường | Bình thường |

- An toàn hơn: VM không tự gửi dữ liệu ra Internet khi chưa được cho phép.
- Default outbound access đang bị Microsoft loại bỏ dần, nên VNet mới về sau mặc định là private subnet.
- Có thể đổi sau khi tạo subnet; VM đang chạy cần **Stop (deallocate) rồi Start** để có hiệu lực.
- Khi lab: VM trong private subnet không chạy được `apt update` hay `curl` nếu chưa có outbound.

### Service Endpoints

- Cho traffic từ subnet đến dịch vụ PaaS (Storage, SQL, Key Vault...) **đi theo backbone Microsoft**, và dịch vụ **nhận biết được subnet nguồn**.
- Nhờ đó, firewall của dịch vụ có thể cho phép **chỉ subnet này** truy cập và chặn Internet.
- Dịch vụ **vẫn dùng IP public**, VNet không có thêm IP private nào.
- **Service endpoint policy:** giới hạn subnet chỉ được truy cập **đúng các resource chỉ định** (ví dụ vài storage account cụ thể), chống chép dữ liệu ra storage account lạ.
- *Network identifier subscription / Network identifier:* trường mới trên Portal, chưa ghi chú, cần đọc tài liệu chính thức.

### Subnet Delegation

- **Giao quyền quản lý subnet cho một dịch vụ Azure**, để dịch vụ đó tự triển khai hạ tầng của nó (NIC, policy) vào subnet.
- Ví dụ:

| Dịch vụ | Delegate cho |
| --- | --- |
| App Service / Functions (VNet Integration) | `Microsoft.Web/serverFarms` |
| Container Instances | `Microsoft.ContainerInstance/containerGroups` |
| SQL Managed Instance | `Microsoft.Sql/managedInstances` |
| PostgreSQL / MySQL Flexible Server | `Microsoft.DBforPostgreSQL/flexibleServers`, `Microsoft.DBforMySQL/flexibleServers` |
| Private DNS Resolver | `Microsoft.Network/dnsResolvers` |

- **Mỗi subnet chỉ delegate cho một dịch vụ**, thường không đặt tài nguyên khác chung.
- Dịch vụ có thể tự thêm policy vào subnet mà bạn không xoá được.
- Không bỏ delegation khi dịch vụ còn đang dùng subnet.
- Mỗi dịch vụ có yêu cầu kích thước riêng (ví dụ SQL MI tối thiểu `/27`).

### Network Policy for Private Endpoints

Quyết định **NSG và UDR có tác động lên traffic đi đến Private Endpoint** trong subnet hay không. Mặc định ban đầu Azure **bỏ qua** NSG/UDR với Private Endpoint.

| Giá trị | NSG áp dụng | UDR áp dụng |
| --- | --- | --- |
| Disabled | Không | Không |
| Network security groups | **Có** | Không |
| Route tables | Không | **Có** |
| Enabled | **Có** | **Có** |

- Bật NSG: giới hạn subnet nào được truy cập Private Endpoint.
- Bật Route table: ép traffic đến Private Endpoint đi qua Azure Firewall (kiến trúc hub-spoke).
- Chỉ ảnh hưởng traffic **đến** Private Endpoint; tài nguyên khác trong subnet vẫn chịu NSG/UDR bình thường.

### So sánh nhanh

| Tuỳ chọn | Mục đích |
| --- | --- |
| Private subnet | Tắt việc tự động ra Internet |
| Service Endpoint | Subnet truy cập PaaS qua backbone, dịch vụ vẫn dùng IP public |
| Private Endpoint | Đưa dịch vụ PaaS **vào** VNet bằng IP private |
| Subnet Delegation | Cho dịch vụ PaaS **triển khai hạ tầng vào** subnet |
| Private endpoint network policy | Cho NSG/UDR áp dụng lên traffic đến Private Endpoint |

## Các loại IP traffic được hỗ trợ

- Hỗ trợ các giao thức IP chuẩn, gồm **TCP**, **UDP**, **ICMP**.
- **Bị chặn:** multicast, broadcast, gói IP-in-IP và GRE (Generic Routing Encapsulation).
- **Không thể ping Azure gateway** hay dùng các công cụ như `tracert`.
- **VLAN Layer 2 truyền thống không được hỗ trợ**.

| Loại traffic | Trạng thái |
| --- | --- |
| TCP, UDP, ICMP | Hỗ trợ |
| Multicast | Chặn |
| Broadcast | Chặn |
| IP-in-IP | Chặn |
| GRE | Chặn |
| VLAN Layer 2 | Không hỗ trợ |

## IPv6

- VNet là **dual stack**: có thể gán đồng thời dải địa chỉ **IPv4 và IPv6**.
- IPv6 được hỗ trợ trong **NSG, UDR, Load Balancer, peering**, v.v.
- **NIC không thể chỉ có IPv6**, luôn phải có IPv4 đi kèm.
- Có thể bật IPv6 cho **tài nguyên đã tạo** (có thể cần **khởi động lại**).
- Hỗ trợ **ExpressRoute private peering**.
- **Public IP** có thể là IPv4 hoặc IPv6.

## Các cách truy cập từ bên ngoài (external access)

> Phần này không lấy từ slide, mà tổng hợp từ kiến thức về Azure. Bài tập thực hành nằm trong [bai-tap-network.md](bai-tap-network.md).

Chia làm 3 nhóm theo chiều traffic:

- **Inbound:** từ Internet vào tài nguyên trong VNet.
- **Outbound:** từ VNet ra Internet.
- **Hybrid:** kết nối giữa mạng on-premises (công ty, máy cá nhân) và VNet.

### Inbound: Internet → VNet

| Cách | Layer | Dùng khi | Ghi chú |
| --- | --- | --- | --- |
| **Public IP gắn trực tiếp vào NIC của VM** | L3/L4 | Lab, test nhanh | Đơn giản nhất nhưng kém an toàn; bắt buộc lọc bằng NSG |
| **Azure Load Balancer (Public)** | L4 (TCP/UDP) | Phân tải cho nhiều VM, mọi giao thức TCP/UDP | Có health probe, inbound NAT rule để vào từng VM |
| **Application Gateway** | L7 (HTTP/HTTPS) | Web app trong một region | Routing theo path/host, TLS termination, có WAF |
| **Azure Front Door** | L7, global | Web app nhiều region, cần CDN | Điểm vào toàn cầu tại edge của Microsoft, có WAF |
| **Traffic Manager** | DNS | Phân phối giữa nhiều region | Chỉ trả về DNS, traffic không đi qua nó |
| **Azure Firewall (DNAT rule)** | L3–L7 | Kiến trúc hub-spoke, cần kiểm soát tập trung | Dịch Public IP:port của firewall sang IP private bên trong |
| **Azure Bastion** | Quản trị | SSH/RDP vào VM qua trình duyệt | VM không cần public IP |
| **Just-In-Time VM access** (Defender for Cloud) | Quản trị | Mở cổng SSH/RDP tạm thời | Tự động thêm và gỡ rule NSG theo thời gian |
| **Public endpoint của dịch vụ PaaS** | — | Storage, SQL, App Service... | Hạn chế bằng firewall của dịch vụ hoặc service endpoint |

### Outbound: VNet → Internet

| Cách | Ghi chú |
| --- | --- |
| **Default outbound access** | IP ngẫu nhiên do Azure cấp, không cố định. Microsoft đang loại bỏ dần; VNet mới tạo từ 2026 mặc định là **private subnet** (không có outbound ngầm định) |
| **Public IP trên VM** | VM dùng chính IP đó để đi ra |
| **Load Balancer outbound rule** | Các VM trong backend pool dùng chung Public IP của LB |
| **NAT Gateway** | Cách được khuyến nghị: IP outbound cố định, nhiều SNAT port, gắn theo subnet |
| **Azure Firewall** | Lọc outbound theo FQDN, tập trung cho cả hub-spoke (dùng UDR trỏ về firewall) |

Thứ tự ưu tiên khi một VM có nhiều cách đi ra: **NAT Gateway → Public IP trên VM → Load Balancer outbound rule → default outbound**. Nếu UDR trỏ `0.0.0.0/0` về firewall thì traffic đi qua firewall.

### Hybrid: on-premises ↔ VNet

| Cách | Đi qua | Ghi chú |
| --- | --- | --- |
| **VPN Gateway Point-to-Site (P2S)** | Internet, mã hoá | Từng máy cá nhân kết nối vào VNet (OpenVPN, IKEv2, SSTP) |
| **VPN Gateway Site-to-Site (S2S)** | Internet, IPsec | Cả mạng văn phòng kết nối vào VNet |
| **ExpressRoute** | Đường riêng qua nhà cung cấp | Không đi qua Internet, băng thông lớn, độ trễ ổn định, đắt |
| **Azure Virtual WAN** | Kết hợp | Gom VPN, ExpressRoute, nhiều VNet vào một hub do Microsoft quản lý |
| **Private Endpoint / Private Link** | Qua VPN hoặc ExpressRoute | Truy cập dịch vụ PaaS bằng IP private từ on-premises |

### Chọn nhanh

- Web app một region → **Application Gateway** (hoặc Load Balancer nếu không phải HTTP).
- Web app nhiều region → **Front Door**.
- Quản trị VM → **Bastion** hoặc **JIT**, tránh mở cổng 22/3389 ra Internet.
- VM cần IP outbound cố định → **NAT Gateway**.
- Nhân viên làm việc từ xa → **P2S VPN**. Văn phòng → **S2S VPN**. Yêu cầu cao về băng thông và độ ổn định → **ExpressRoute**.

## VNet Peering

> Tổng hợp từ màn hình **VNet → Peerings → + Add** trên Azure Portal (ví dụ: tạo peering từ `app1` sang `app2`).

- Peering nối **2 VNet** để tài nguyên hai bên nói chuyện với nhau bằng **IP private**, traffic đi trên **backbone Microsoft** (không qua Internet, không cần gateway).
- Cùng region gọi là **VNet peering**, khác region gọi là **Global VNet peering**.
- Một peering gồm **2 link, mỗi VNet giữ một link**. Portal tạo cả hai link cùng lúc. Trạng thái phải là **Connected** ở cả hai phía thì mới thông.
- **Address space hai VNet không được trùng nhau.**
- Peering **không bắc cầu (non-transitive)**: A↔B và B↔C **không** có nghĩa A nói chuyện được với C.
- Tính phí theo **lượng dữ liệu vào và ra** qua peering (global peering đắt hơn).

Màn hình chia làm 2 nửa:

| Phần | Link được tạo trên | Hướng |
| --- | --- | --- |
| **Remote virtual network** | VNet bên kia (`app2`) | `app2` → `app1` |
| **Local virtual network** | VNet đang mở (`app1`) | `app1` → `app2` |

### Remote virtual network summary

| Tuỳ chọn | Ý nghĩa |
| --- | --- |
| **Peering link name** | Tên link nằm trên VNet **remote** (`app2`). Nên đặt theo hướng từ `app2` sang, ví dụ `app2_to_app1` |
| **Peering type** | **Virtual network**: nối toàn bộ address space hai VNet (thường dùng). **Subnet**: chỉ nối **các subnet được chọn**, phần còn lại không thấy nhau; dùng khi muốn giới hạn phạm vi hoặc khi một phần address space bị trùng |
| **I know my resource ID** | Nhập thẳng **Resource ID** của VNet remote thay vì chọn từ danh sách. Dùng khi VNet nằm ở **subscription hoặc tenant khác** mà Portal không liệt kê được |
| **Subscription / Virtual network** | Chọn VNet remote cần nối |
| **Enable IPv6 only peering** | Chỉ peering dải **IPv6** (đi kèm kiểu Subnet). Bị mờ khi VNet chưa có subnet IPv6 |

### Remote virtual network peering settings (cấu hình trên link của `app2`)

| Tuỳ chọn | Thuộc tính | Ý nghĩa |
| --- | --- | --- |
| **Allow 'app2' to access 'app1'** | `allowVirtualNetworkAccess` | Cho phép `app2` gửi traffic tới `app1`. **Mặc định bật**. Tắt đi thì peering vẫn tồn tại nhưng bị chặn chiều này |
| **Allow 'app2' to receive forwarded traffic from 'app1'** | `allowForwardedTraffic` | Cho `app2` nhận traffic **không xuất phát từ `app1`** mà được một thiết bị trong `app1` (NVA, Azure Firewall) **chuyển tiếp** sang. Cần bật trong hub-spoke có firewall ở hub |
| **Allow gateway or route server in 'app2' to forward traffic to 'app1'** | `allowGatewayTransit` | `app2` là **hub** có VPN Gateway, ExpressRoute Gateway hoặc Route Server, và **cho `app1` dùng chung** gateway đó để ra on-premises |
| **Enable 'app2' to use 'app1's remote gateway or route server** | `useRemoteGateways` | Ngược lại: `app2` là **spoke**, đi ra on-premises qua gateway của `app1` |

### Local virtual network summary và settings (cấu hình trên link của `app1`)

Giống hệt phần remote nhưng đảo chiều:

- **Peering link name:** tên link nằm trên `app1`, ví dụ `app1_to_app2`.
- **Allow 'app1' to access 'app2':** cho `app1` gửi traffic tới `app2`.
- **Allow 'app1' to receive forwarded traffic from 'app2':** cho `app1` nhận traffic do NVA trong `app2` chuyển tiếp.
- **Allow gateway or route server in 'app1' to forward traffic to 'app2':** `app1` là hub, cho `app2` dùng gateway.
- **Enable 'app1' to use 'app2's remote gateway:** `app1` là spoke, dùng gateway của `app2`.

### Quy tắc khi dùng gateway transit

- **Use remote gateway** ở một phía **bắt buộc** phía kia bật **Allow gateway transit**, và phía kia phải **có gateway thật**.
- VNet bật *Use remote gateway* **không được có gateway riêng**.
- Một link **không bật đồng thời** *Allow gateway transit* và *Use remote gateway*.
- Mỗi VNet chỉ dùng **gateway remote của một VNet**.

### Cấu hình theo tình huống

| Tình huống | Access (2 phía) | Forwarded traffic | Gateway transit | Use remote gateway |
| --- | --- | --- | --- | --- |
| Hai VNet nói chuyện trực tiếp (lab `app1`↔`app2`) | ✅ | ❌ | ❌ | ❌ |
| Hub có Azure Firewall/NVA, spoke đi qua firewall | ✅ | ✅ trên link của spoke | ❌ | ❌ |
| Hub có VPN Gateway, spoke ra on-premises qua hub | ✅ | tuỳ | ✅ trên link của hub | ✅ trên link của spoke |
| Chỉ cho một chiều truy cập | ✅ một phía, ❌ phía kia | ❌ | ❌ | ❌ |

> Với lab chỉ nối `app1` và `app2`: giữ mặc định (2 ô *Allow access* được tick, 4 ô còn lại bỏ trống), đặt tên link `app1_to_app2` (local) và `app2_to_app1` (remote).

### Peering giữa 2 tenant khác nhau

- Tài khoản tạo peering cần quyền **Network Contributor** (hoặc quyền `peer` trên VNet) **ở cả hai tenant**, thường bằng cách mời làm guest user vào tenant kia.
- Trên Portal tick **I know my resource ID** rồi dán Resource ID của VNet bên kia (`/subscriptions/<id>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>`). Portal sẽ yêu cầu chọn **Directory** để xác thực.
- Nếu không có quyền cả hai phía: mỗi tenant **tự tạo link của mình**. Link đầu tiên ở trạng thái **Initiated**, khi phía kia tạo link ngược lại thì cả hai chuyển sang **Connected**.

### Lưu ý sau khi tạo

- Khi **thêm hoặc sửa address space** của một VNet đã peering, link chuyển sang trạng thái cần đồng bộ: bấm **Sync** trên peering.
- **DNS:** Azure DNS mặc định không phân giải tên VM giữa 2 VNet. Dùng **Private DNS Zone** liên kết cả hai VNet, hoặc dùng IP.
- **NSG** vẫn áp dụng. Service tag `VirtualNetwork` **bao gồm** address space của VNet đã peering.
- Kiểm tra route bằng **Effective routes** trên NIC của VM: phải có route với next hop type là **VNet peering**.

## Bổ sung (ngoài slide)

### Các dải private RFC 1918

| Dải | Từ | Đến |
| --- | --- | --- |
| `10.0.0.0/8` | 10.0.0.0 | 10.255.255.255 |
| `172.16.0.0/12` | 172.16.0.0 | 172.31.255.255 |
| `192.168.0.0/16` | 192.168.0.0 | 192.168.255.255 |

### Vì sao /29 chỉ còn 3 IP?

/29 có 8 địa chỉ, Azure giữ lại 5 địa chỉ trong mỗi subnet: 8 − 5 = **3**.

Ví dụ với subnet `10.0.0.0/29`:

| Địa chỉ | Mục đích |
| --- | --- |
| `10.0.0.0` | Địa chỉ mạng |
| `10.0.0.1` | Default gateway |
| `10.0.0.2`, `10.0.0.3` | Azure DNS |
| `10.0.0.4` – `10.0.0.6` | **Dùng được** |
| `10.0.0.7` | Broadcast |

Công thức: **IP dùng được = 2^(32 − prefix) − 5**

### Liên hệ với traffic

- Azure VNet là mạng **Layer 3 ảo hoá**, nên không có broadcast domain hay VLAN như mạng vật lý. Mô hình phân tách mạng của Azure là **VNet, subnet và NSG**.
- Địa chỉ `.1` (default gateway) là địa chỉ ảo của Azure. Nó không phản hồi ping, vì vậy `tracert` không hiển thị hop thật bên trong VNet.
- Muốn kiểm tra kết nối, dùng **Network Watcher** (IP flow verify, Connection troubleshoot) hoặc test trực tiếp bằng TCP (ví dụ `Test-NetConnection -Port 443` trên PowerShell).
- Ping giữa hai VM chỉ thành công khi NSG và firewall của hệ điều hành cho phép ICMP.
