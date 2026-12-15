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

---

# Azure Load Balancer

> Phần này tổng hợp từ kiến thức về Azure, không lấy từ slide. Giá và giới hạn thay đổi theo thời gian, hãy đối chiếu tài liệu chính thức trước khi dùng cho việc thật.

## Tổng quan

- **Azure Load Balancer (LB)** là dịch vụ cân bằng tải **Layer 4** (TCP/UDP), phân phối **flow** đến các tài nguyên trong backend pool.
- Hoạt động kiểu **pass-through**: LB không kết thúc kết nối, không đọc nội dung HTTP, không giải mã TLS. Client nối thẳng tới VM, chỉ có địa chỉ đích được dịch (DNAT).
- Hiệu năng cao, độ trễ thấp, xử lý hàng triệu flow.
- LB **không** làm: routing theo URL/host, TLS termination, WAF, cookie affinity. Những việc đó thuộc về **Application Gateway** hoặc **Front Door**.

## Các loại LB

| Loại | Frontend | Dùng khi |
| --- | --- | --- |
| **Public (external) LB** | Public IP | Đưa traffic từ Internet vào các VM (web server, game server...) |
| **Internal (private) LB** | IP private trong một subnet | Phân tải giữa các tầng bên trong (web → app → DB), hoặc từ on-premises qua VPN/ExpressRoute |
| **Cross-region (Global) LB** | Public IP anycast tĩnh toàn cầu | Phân tải giữa nhiều **Public LB regional** ở các region khác nhau, có failover giữa region |
| **Gateway LB** | IP private | Chèn thiết bị mạng bên thứ ba (firewall, IDS/IPS - NVA) vào đường đi của traffic một cách trong suốt |

## SKU

| | Basic | Standard | Gateway |
| --- | --- | --- | --- |
| Trạng thái | **Đã ngừng hỗ trợ (30/09/2025)**, không dùng nữa | Dùng cho mọi triển khai mới | Chuyên cho NVA |
| SLA | Không | **99.99%** | |
| Availability Zones | Không | **Có** (zonal hoặc zone-redundant) | |
| Backend pool | Tối đa 300, chỉ VM trong 1 availability set hoặc VMSS | Tối đa khoảng 1000 instance, mọi VM/VMSS trong VNet | |
| Bảo mật | Mở mặc định | **Đóng mặc định**, phải có NSG cho phép | |
| Health probe | TCP, HTTP | TCP, HTTP, HTTPS | |
| HA Ports | Không | Có (Internal LB) | |
| Metrics, diagnostics | Rất hạn chế | Azure Monitor đầy đủ | |
| Tính phí | Miễn phí | Có | Có |

> Không trộn SKU: Public IP và LB phải **cùng SKU** (Standard với Standard). Thực tế chỉ cần dùng Standard.

## Các thành phần

```
Client → Frontend IP ──► Load-balancing rule ──► Backend pool (VM1, VM2, ...)
                              ▲
                       Health probe (kiểm tra từng VM)
```

### 1. Frontend IP configuration

- Địa chỉ mà client gọi tới. Public LB dùng **Public IP Standard** (luôn **Static**); Internal LB dùng IP private của subnet (static hoặc dynamic).
- Một LB có thể có **nhiều frontend IP**, mỗi IP phục vụ một dịch vụ khác nhau.
- Public IP Standard có thể là **zone-redundant** (tồn tại ở mọi zone) hoặc **zonal** (gắn một zone).

### 2. Backend pool

- Danh sách tài nguyên nhận traffic. Hai cách cấu hình:
  - **Theo NIC:** chọn NIC của VM/VMSS. Các VM phải nằm trong **cùng VNet** với LB.
  - **Theo địa chỉ IP:** nhập IP private, dùng cho container hoặc tài nguyên không có NIC trong Portal. IP phải nằm trong VNet của LB.
- Có thể gồm VM đơn lẻ, VM trong availability set, hoặc **Virtual Machine Scale Set (VMSS)**.
- Một NIC có thể thuộc nhiều backend pool (của nhiều LB khác nhau, nhưng tối đa một LB public và một LB internal).
- Nên đặt các VM ở **availability set hoặc khác zone** để một lỗi phần cứng không làm cả pool chết.

### 3. Health probe

LB gửi probe đến từng instance để quyết định **instance nào được nhận traffic mới**.

| Giao thức | Điều kiện coi là healthy |
| --- | --- |
| **TCP** | Bắt tay 3 bước thành công trên cổng chỉ định |
| **HTTP** | Đường dẫn probe (ví dụ `/`) trả về **HTTP 200** trong thời gian timeout |
| **HTTPS** | Giống HTTP nhưng qua TLS (LB **không kiểm tra chứng chỉ**, self-signed vẫn được) |

- Tham số: **port**, **path** (HTTP/HTTPS), **interval** (khoảng cách giữa 2 probe, tối thiểu 5 giây), **số lần fail liên tiếp** (probe threshold) trước khi đánh dấu unhealthy. Giá trị mặc định khác nhau giữa Portal và CLI (CLI: 15 giây, 2 lần), nên kiểm tra khi tạo.
- Nguồn probe luôn là IP ảo **`168.63.129.16`** (dịch vụ nền tảng của Azure). **Không được chặn IP này** trong NSG hay firewall của hệ điều hành. NSG có sẵn rule mặc định `AllowAzureLoadBalancerInBound` (service tag `AzureLoadBalancer`) để cho phép.
- Khi probe fail:
  - **Không gửi flow mới** đến instance đó.
  - Các kết nối **TCP đang có vẫn tiếp tục** cho tới khi kết thúc; UDP không bảo đảm.
  - Khi probe thành công trở lại, instance **tự quay lại pool**.
  - Nếu **mọi** instance đều unhealthy: không có flow mới nào được gửi đi (Standard LB vẫn giữ các kết nối TCP đang có).
- Ứng dụng nên có endpoint health riêng (ví dụ `/healthz`) phản ánh tình trạng thật, thay vì chỉ kiểm tra port mở.

### 4. Load-balancing rule

Quy định: *traffic vào frontend IP:port nào thì chuyển đến backend pool:port nào, dùng probe nào*.

| Tuỳ chọn | Ý nghĩa |
| --- | --- |
| Frontend IP, protocol (TCP/UDP/All), port | Điểm vào |
| Backend pool, backend port | Đích; backend port **có thể khác** frontend port (80 → 8080) |
| Health probe | Probe quyết định instance nào healthy |
| **Session persistence** (distribution mode) | Xem bảng bên dưới |
| **Idle timeout** | Thời gian giữ kết nối TCP không có dữ liệu: 4 đến 30 phút (mặc định 4) |
| **TCP reset** | Gửi RST khi hết idle timeout để hai phía biết kết nối đã đóng |
| **Floating IP** (Direct Server Return) | Giữ nguyên IP đích là frontend IP khi đến VM, cần cho SQL Always On, nhiều IP trên cùng cổng |
| **Outbound SNAT** | Có dùng rule này để SNAT cho traffic ra hay không (nên tắt khi dùng outbound rule riêng hoặc NAT Gateway) |
| **HA Ports** | Rule với protocol `All` và port `0`: cân bằng **mọi cổng, mọi giao thức** cùng lúc. Chỉ có ở **Internal Standard LB**, dùng cho NVA |

**Distribution mode (thuật toán chia tải):**

| Mode | Hash theo | Hiệu ứng |
| --- | --- | --- |
| **Default (5-tuple)** | IP nguồn, cổng nguồn, IP đích, cổng đích, giao thức | Mỗi kết nối mới có thể vào VM khác nhau. Cùng một kết nối luôn đến cùng VM |
| **Client IP (2-tuple)** | IP nguồn, IP đích | Cùng client IP luôn vào cùng VM (sticky) |
| **Client IP and protocol (3-tuple)** | IP nguồn, IP đích, giao thức | Giống 2-tuple nhưng tách theo TCP/UDP |

> Vì là hash chứ không phải round-robin, khi test bằng trình duyệt (giữ kết nối keep-alive) bạn có thể thấy cứ vào một VM. Dùng `curl` nhiều lần (mỗi lần cổng nguồn khác nhau) hoặc gọi từ nhiều máy để thấy luân phiên. Phân bố là **ngẫu nhiên theo hash**, không đảm bảo xen kẽ đúng thứ tự A-B-A-B.

### 5. Inbound NAT rule

- Ánh xạ một **cổng riêng của frontend** sang **một VM cụ thể** (không chia tải).
- Ví dụ: `PublicIP:50001 → VM1:22`, `PublicIP:50002 → VM2:22` để SSH vào từng VM qua một IP chung.
- Có thể tạo theo từng VM, hoặc **theo pool** (tự cấp dãy cổng cho các instance, hợp với VMSS).
- Chỉ nên dùng cho lab. Môi trường thật dùng **Bastion** hoặc **JIT**.

### 6. Outbound rule và SNAT

- Khi VM đi ra Internet qua LB, địa chỉ nguồn bị đổi sang Public IP của LB bằng **SNAT**. Mỗi Public IP có khoảng **64.000 cổng SNAT** dùng chung cho cả pool.
- Số cổng chia cho mỗi VM phụ thuộc kích thước backend pool (pool càng lớn, mỗi VM càng ít cổng). Hết cổng sẽ gây **SNAT port exhaustion**: kết nối ra thất bại ngẫu nhiên.
- Giải pháp: thêm Public IP vào outbound rule, **hoặc dùng NAT Gateway** (khuyến nghị). Khi subnet có NAT Gateway, nó được ưu tiên hơn outbound rule của LB.
- **Standard LB không tự cho VM ra Internet** nếu bạn chưa cấu hình outbound (rule, NAT Gateway hoặc Public IP). Đây là nguyên nhân hay gặp khi `apt update` bị treo trong lab.
- Traffic **nội bộ trong VNet** không đi qua SNAT.

## Bảo mật

- Standard LB **đóng theo mặc định**: phải có **NSG** (gắn vào subnet hoặc NIC) cho phép traffic đến cổng backend. Thiếu NSG thì client không vào được, dù LB cấu hình đúng.
- NSG áp dụng trên **VM**, không phải trên LB. Source của traffic client trong NSG là **IP thật của client** (LB pass-through, không che IP nguồn).
- Backend VM **không cần Public IP**. Nên để VM chỉ có IP private, truy cập qua LB.
- Cho phép `AzureLoadBalancer` (168.63.129.16) trong NSG để probe hoạt động.
- Cần lọc tầng ứng dụng, chống tấn công web → đặt **Application Gateway + WAF** hoặc **Front Door** phía trước.
- Public IP Standard hỗ trợ **DDoS protection** (mức Network/IP Protection là tuỳ chọn trả phí; hạ tầng Azure đã có bảo vệ cơ bản).

## Tính sẵn sàng cao

- **Zone-redundant frontend:** frontend tồn tại ở mọi zone, một zone chết thì LB vẫn nhận traffic. Đặt VM ở **nhiều zone** để backend cũng sống sót.
- **Zonal frontend:** gắn một zone cụ thể, dùng khi cần ghim vị trí.
- Nếu không có zone (region không hỗ trợ), dùng **Availability Set** (khác fault domain và update domain).
- **Cross-region LB:** đặt trước nhiều Public LB regional, dùng một IP anycast; nếu cả region lỗi, traffic chuyển sang region khác. Cần **home region** để tạo, backend phải là Standard Public LB.
- **Health probe + nhiều instance** là cơ chế chính để tự loại instance hỏng.

## Hạn chế cần nhớ

- **Hairpin (loopback) của Internal LB:** VM trong backend pool **không gọi được frontend IP của chính Internal LB đó** (kết nối có thể trùng chính nó và bị rớt). Dùng LB riêng cho tầng khác, hoặc gọi trực tiếp.
- LB không giữ session theo cookie (cần App Gateway nếu muốn cookie-based affinity).
- Không hỗ trợ ICMP đến frontend: **không ping được Public IP của LB**; test bằng `curl`, `Test-NetConnection -Port 80` hoặc `tcping`.
- IP nguồn probe và IP của LB không ping được.
- Giới hạn Standard (tham khảo): backend pool khoảng 1000 instance, 600 frontend IP configuration, 1500 rule (rule + inbound NAT). Giới hạn thật xem tài liệu Azure subscription limits.
- Không trộn Basic với Standard trong cùng cấu hình.

## So sánh với các dịch vụ khác

| Dịch vụ | Layer | Phạm vi | Chức năng chính |
| --- | --- | --- | --- |
| **Load Balancer** | L4 | Regional (hoặc Global tier) | Chia tải TCP/UDP, nhanh, rẻ |
| **Application Gateway** | L7 | Regional | Routing theo URL/host, TLS termination, cookie affinity, WAF |
| **Front Door** | L7 | Global | CDN, WAF, tăng tốc, chuyển vùng HTTP/HTTPS |
| **Traffic Manager** | DNS | Global | Trỏ DNS đến endpoint tốt nhất; traffic không đi qua nó |
| **Azure Firewall** | L3–L7 | Regional | Lọc và kiểm soát traffic, không phải để chia tải |

Cách chọn nhanh:

- Traffic không phải HTTP (SQL, game, RDP, MQTT...) hoặc cần tốc độ tối đa → **Load Balancer**.
- Web app một region, cần WAF hoặc URL routing → **Application Gateway**.
- Web app nhiều region, cần CDN → **Front Door**.
- Kết hợp phổ biến: **Front Door → Application Gateway → Load Balancer (internal) → VM**.

## Giám sát và xử lý sự cố

**Metrics (Azure Monitor, cần Standard):**

| Metric | Ý nghĩa |
| --- | --- |
| **Data Path Availability** | Frontend có đang đáp ứng không (gần như 100% khi bình thường) |
| **Health Probe Status** | Tỷ lệ probe thành công; giảm xuống khi VM bị loại. Tách theo **backend IP** để thấy VM nào |
| **Byte Count / Packet Count** | Lưu lượng đi qua LB |
| **SNAT Connection Count** | Số kết nối SNAT; theo dõi để phát hiện cạn cổng |
| **Allocated SNAT Ports / Used SNAT Ports** | Cổng SNAT đã cấp và đã dùng |

Ngoài ra có **Insights → Topology** (sơ đồ trực quan) và **Backend health** (trạng thái từng instance), và có thể bật **diagnostic logs** gửi về Log Analytics.

**Checklist khi không truy cập được qua LB:**

1. Backend VM có đang chạy dịch vụ và **lắng nghe đúng cổng** (`ss -tlnp | grep :80`)?
2. **Probe** đang healthy chưa? Xem *Health Probe Status* / *Backend health*.
3. **NSG** có cho phép cổng dịch vụ từ Internet và cho `AzureLoadBalancer` không?
4. **Firewall trong OS** (ufw, firewalld, Windows Firewall) có chặn cổng hoặc `168.63.129.16` không?
5. Rule có **đúng backend pool, đúng probe, đúng cổng**; VM đã **thực sự nằm trong pool** chưa?
6. Public IP và LB **cùng SKU** chưa? Public IP là Standard Static chưa?
7. Đang test từ một VM trong pool tới Internal LB của chính pool đó (hairpin)?
8. VM ra Internet được chưa (nếu cài gói)? Standard LB cần outbound rule hoặc NAT Gateway.
9. Dùng **Network Watcher → IP flow verify / Connection troubleshoot** để xem NSG có chặn không.

## Chi phí (tham khảo, đối chiếu trang giá của Azure)

| Khoản | Mức tham khảo |
| --- | --- |
| Standard LB, 5 rule đầu | khoảng $0.025/giờ |
| Mỗi rule bổ sung | khoảng $0.01/giờ |
| Dữ liệu xử lý (cả inbound lẫn outbound) | khoảng $0.005/GB |
| Public IP Standard | khoảng $0.005/giờ |
| Cross-region LB | tính thêm phí theo giờ và dữ liệu |
| Basic LB | miễn phí nhưng đã ngừng hỗ trợ |

- Standard LB **tính tiền ngay khi tạo**, kể cả không có traffic. Lab xong nên xoá cả resource group.
- Đã tính cả 2 VM B1s và Public IP, để quên 1 tháng khoảng **$45** như đề bài.

## Tạo bằng Azure CLI (mẫu cho lab 2 web server)

> Hỏi xác nhận và kiểm tra subscription (`az account show`) trước khi chạy. Đây là mẫu, đổi tên và region cho phù hợp.

```powershell
$rg = "rg-lb-lab"; $loc = "southeastasia"

# 1. Resource group, VNet, subnet, NSG (mở cổng 80)
az group create -n $rg -l $loc
az network vnet create -g $rg -n vnet-lb --address-prefixes 10.0.0.0/16 `
  --subnet-name snet-web --subnet-prefixes 10.0.1.0/24
az network nsg create -g $rg -n nsg-web
az network nsg rule create -g $rg --nsg-name nsg-web -n allow-http `
  --priority 100 --access Allow --protocol Tcp --direction Inbound `
  --destination-port-ranges 80

# 2. Availability set và 2 VM (không Public IP; nginx cài bằng cloud-init)
az vm availability-set create -g $rg -n avset-web
# VM1, VM2: az vm create -g $rg -n vm1 --availability-set avset-web `
#   --vnet-name vnet-lb --subnet snet-web --nsg nsg-web --public-ip-address "" `
#   --image Ubuntu2204 --size Standard_B1s --custom-data cloud-init.txt ...

# 3. Public IP + Load Balancer + backend pool + probe + rule
az network public-ip create -g $rg -n pip-lb --sku Standard --allocation-method Static
az network lb create -g $rg -n lb-web --sku Standard `
  --public-ip-address pip-lb --frontend-ip-name fe-web --backend-pool-name be-web
az network lb probe create -g $rg --lb-name lb-web -n probe-http `
  --protocol Http --port 80 --path / --interval 5 --threshold 2
az network lb rule create -g $rg --lb-name lb-web -n rule-http `
  --protocol Tcp --frontend-port 80 --backend-port 80 `
  --frontend-ip-name fe-web --backend-pool-name be-web --probe-name probe-http

# 4. Gắn NIC của từng VM vào backend pool (lặp cho vm2)
az network nic ip-config address-pool add -g $rg --nic-name vm1VMNic `
  --ip-config-name ipconfigvm1 --lb-name lb-web --address-pool be-web

# 5. Test: gọi nhiều lần
1..10 | ForEach-Object { curl.exe -s http://<public-ip> }

# 6. Dọn dẹp
az group delete -n $rg --yes --no-wait
```

Trang chủ nginx nên in ra tên VM để phân biệt (ví dụ trong cloud-init: `echo "Hello from $(hostname)" > /var/www/html/index.html`).

**Thử failover:** trên một VM chạy `sudo systemctl stop nginx`, đợi khoảng 10–30 giây, chạy lại vòng `curl`: chỉ còn một tên VM. Xem *Health Probe Status* (tách theo backend IP) trong **Metrics** của LB để thấy VM bị loại. `sudo systemctl start nginx` thì VM quay lại.

## Tóm tắt nhanh

- LB = **L4, pass-through, hash 5-tuple**, không phải round-robin.
- Gồm **frontend IP, backend pool, health probe, load-balancing rule** (cộng inbound NAT rule và outbound rule).
- **Standard SKU**: bảo mật mặc định đóng (cần NSG), hỗ trợ zone, SLA 99.99%. Basic đã ngừng.
- Probe đến từ **168.63.129.16**, không được chặn.
- Probe fail → **ngừng gửi flow mới**, TCP đang chạy vẫn tiếp tục; probe ok lại → tự quay về pool.
- Standard LB **không tự cho VM ra Internet**: dùng **NAT Gateway** hoặc outbound rule.
- Cần L7 (URL, WAF, TLS) → **Application Gateway / Front Door**, không phải LB.
- Lab xong **xoá resource group** để khỏi mất tiền.

---

## Tạo rule trên Azure Portal (Create load balancer → tab Inbound rules)

> Tổng hợp từ hai panel trên Portal khi tạo LB: **Add load balancing rule** và **Add inbound NAT rule**. Hai loại rule này có mục đích khác nhau:

| | Load balancing rule | Inbound NAT rule |
| --- | --- | --- |
| Mục đích | **Chia tải** một cổng cho **cả backend pool** | Chuyển **một cổng riêng** đến **một VM cụ thể** |
| Cần health probe | Có | Không |
| Ví dụ | `PublicIP:80` → nginx trên VM1 hoặc VM2 | `PublicIP:50001` → `VM1:22` (SSH) |
| Dùng cho lab này | **Bắt buộc** | Tuỳ chọn (để SSH vào từng VM khi VM không có Public IP) |

Thứ tự nên làm: tạo **Frontend IP** và **Backend pool** ở các tab trước, vì panel rule chỉ cho chọn những thứ đã có. Ô **Health probe** sẽ mờ ("No existing probes") cho đến khi bạn bấm **Create new** để tạo probe.

### 1. Add load balancing rule

| Ô | Ý nghĩa | Gợi ý cho lab nginx |
| --- | --- | --- |
| **Name** | Tên rule | `rule-http` |
| **IP version** | IPv4 hoặc IPv6, phải khớp với frontend IP | IPv4 |
| **Frontend IP address** | Frontend IP nhận traffic (chọn từ tab *Frontend IP configuration*) | Public IP đã tạo |
| **Backend pool** | Nhóm VM nhận traffic (chọn từ tab *Backend pools*) | Pool chứa 2 VM nginx |
| **Protocol** | TCP hoặc UDP | TCP |
| **Port** | **Cổng frontend**: cổng mà client gọi tới | 80 |
| **Backend port** | Cổng trên VM nhận traffic, **có thể khác** cổng frontend | 80 |
| **Health probe** | Probe dùng để biết VM nào healthy. Bấm **Create new** để tạo (protocol, port, path, interval) | HTTP, port 80, path `/` |
| **Session persistence** | Xem bảng bên dưới | None |
| **Idle timeout (minutes)** | Thời gian giữ kết nối TCP khi không có dữ liệu. Mặc định **4**, tối đa 30 | Giữ 4 |
| **Enable TCP Reset** | Gửi gói RST khi hết idle timeout, để hai phía biết kết nối đã đóng thay vì treo | Tuỳ chọn, bật cũng được |
| **Enable Floating IP** | Giữ nguyên **IP đích là frontend IP** khi gói tin đến VM (Direct Server Return). VM phải được cấu hình loopback với IP đó. Cần cho SQL Always On | **Bỏ trống** |
| **Outbound SNAT** | Xem bên dưới | Giữ mặc định (khuyến nghị) |

**Session persistence (chế độ chia tải):**

| Giá trị trên Portal | Hash theo | Ý nghĩa |
| --- | --- | --- |
| **None** | 5-tuple (IP nguồn, cổng nguồn, IP đích, cổng đích, giao thức) | Mặc định. Kết nối mới có thể vào VM khác nhau. Dùng để thấy phản hồi **luân phiên** giữa 2 VM |
| **Client IP** | 2-tuple (IP nguồn, IP đích) | Cùng client IP luôn vào cùng một VM (sticky) |
| **Client IP and protocol** | 3-tuple (thêm giao thức) | Giống trên nhưng tách TCP và UDP |

**Outbound source network address translation (SNAT)**, chọn 1 trong 2:

| Lựa chọn | Ý nghĩa |
| --- | --- |
| **(Recommended) Use outbound rules to provide backend pool members access to the internet** | VM ra Internet qua **outbound rule** (tab *Outbound rules* kế tiếp), kiểm soát được số Public IP và cổng SNAT. Hoặc dùng NAT Gateway ở subnet |
| **Use default port allocation to provide backend pool members with a minimal set of SNAT ports** | Dùng cấp phát mặc định, số cổng SNAT rất ít, dễ **cạn cổng**. Không khuyến nghị |

> Lưu ý: cổng SNAT không liên quan đến traffic **vào**. Rule này chỉ ảnh hưởng đến việc VM trong pool **đi ra** Internet (ví dụ `apt update`). Với lab, nếu VM chưa có outbound thì cài nginx sẽ treo, nên cài nginx bằng cloud-init hoặc cấu hình outbound/NAT Gateway trước.

### 2. Add inbound NAT rule

Panel hiện cảnh báo đỏ: **Inbound NAT rule v1 sẽ bị ngừng ngày 30/09/2027**, nên tạo bằng **v2** (chọn *Type = Backend pool*).

| Ô | Ý nghĩa |
| --- | --- |
| **Name** | Tên rule, ví dụ `nat-ssh` |
| **Type** | **Azure virtual machine**: kiểu **v1**, một rule trỏ tới **một VM** và một cổng. **Backend pool**: kiểu **v2**, một rule áp dụng cho **cả pool**, mỗi VM được cấp một cổng frontend khác nhau. Khi chọn *Backend pool*, các ô bên dưới đổi thành khoảng cổng frontend bắt đầu và số instance tối đa |
| **Target virtual machine** | (Chỉ v1) VM đích. *None* nghĩa là chưa chọn |
| **Frontend IP address** | Frontend IP của LB để nhận kết nối (bắt buộc có ít nhất một frontend) |
| **Frontend Port** | Cổng trên frontend, ví dụ `50001`. Mỗi VM dùng **một cổng khác nhau** |
| **Service Tag** | **Custom** (tự nhập cổng) hoặc chọn sẵn dịch vụ như **SSH**, **RDP**, **HTTP**... để Portal tự điền backend port và protocol |
| **Backend port** | Cổng trên VM, ví dụ `22` cho SSH |
| **Protocol** | TCP hoặc UDP |
| **Enable TCP Reset** | Gửi RST khi hết idle timeout |
| **Idle timeout (minutes)** | Mặc định 4, tối đa 30. Với SSH nên tăng lên để phiên không bị ngắt |
| **Enable Floating IP** | Giống rule chia tải; thường bỏ trống |

Ví dụ SSH vào 2 VM bằng một Public IP (v1):

| Rule | Frontend port | Target VM | Backend port |
| --- | --- | --- | --- |
| `nat-ssh-vm1` | 50001 | vm1 | 22 |
| `nat-ssh-vm2` | 50002 | vm2 | 22 |

Khi đó `ssh -p 50001 user@<public-ip>` vào vm1, `ssh -p 50002 user@<public-ip>` vào vm2. Nhớ mở các cổng này (hoặc 22) trong **NSG**.

### Các điểm dễ nhầm

- **Port** (rule chia tải) là cổng **frontend**; **Backend port** là cổng **trên VM**. Hai cổng có thể khác nhau.
- Rule chia tải **bắt buộc có health probe**; NAT rule thì không.
- Cùng một frontend IP và cùng cổng/giao thức **không thể** có hai rule trùng nhau (ví dụ rule chia tải TCP 80 và NAT rule TCP 80 trên cùng IP).
- Rule không tự mở cổng: vẫn cần **NSG** cho phép (80 cho web, 22 cho SSH).
- Có thể tạo rule sau khi LB đã tạo xong, trong **LB → Settings → Load balancing rules / Inbound NAT rules**.

---

## Ý nghĩa và khi nào nên dùng: Load balancing rule và Inbound NAT rule

### Load balancing rule

**Ý nghĩa:** rule nói với LB rằng *"traffic đến `frontend IP:port` này thì chia cho các VM khỏe trong backend pool, ở `backend port` kia"*. Mỗi kết nối mới được hash để chọn một VM, và health probe loại VM hỏng khỏi danh sách. Client chỉ biết một địa chỉ duy nhất, không biết có bao nhiêu VM phía sau.

**Nên dùng khi:**

| Tình huống | Ví dụ |
| --- | --- |
| Nhiều VM chạy **cùng một dịch vụ** và muốn chia tải | 2 web server nginx cùng phục vụ `:80` (bài lab này) |
| Cần **tự động loại VM hỏng** khỏi luồng traffic | Một VM chết thì client vẫn truy cập được qua VM còn lại |
| Cần **mở rộng** ngang (thêm VM mà client không đổi địa chỉ) | Thêm VM vào pool khi tải tăng, hoặc dùng VMSS |
| Tầng nội bộ cần địa chỉ ổn định | Internal LB trước các VM tầng app hoặc DB (SQL Always On dùng thêm Floating IP) |
| Traffic không phải HTTP | TCP/UDP bất kỳ: MQTT, game server, DNS, syslog |
| Cần cân bằng **mọi cổng** cùng lúc | Rule **HA Ports** (protocol `All`, port `0`) trước NVA/firewall |

**Không nên dùng khi:**
- Cần routing theo URL/host, TLS termination, WAF, cookie affinity → dùng **Application Gateway** hoặc **Front Door**.
- Chỉ có **một VM** và không cần chia tải hay failover → không cần LB.
- Dịch vụ cần client luôn vào đúng một VM nhất định mà phiên lưu cục bộ → có thể dùng **Session persistence = Client IP**, nhưng tốt hơn là lưu session ngoài VM (Redis, DB).

**Việc cần nhớ khi tạo:**
1. Phải có **health probe** (bắt buộc), probe phải khớp với cổng mà ứng dụng thật sự lắng nghe.
2. NSG phải cho phép cổng dịch vụ và `AzureLoadBalancer`.
3. Port frontend và backend port có thể khác nhau (ví dụ 80 → 8080).
4. Một frontend IP + port + protocol chỉ dùng cho **một** rule.

### Inbound NAT rule

**Ý nghĩa:** rule *"kết nối đến `frontend IP:port riêng` thì chuyển thẳng đến **một VM cụ thể** ở `backend port`"*. Không chia tải, không dùng health probe. Mỗi VM có một cổng frontend riêng nên bạn chọn được chính xác VM nào muốn vào.

**Nên dùng khi:**

| Tình huống | Ví dụ |
| --- | --- |
| Cần **vào từng VM riêng lẻ** qua một IP chung của LB | `:50001 → vm1:22`, `:50002 → vm2:22` để SSH |
| VM **không có Public IP** nhưng cần quản trị tạm thời | Lab, test nhanh, tránh trả thêm tiền cho Public IP từng VM hoặc Bastion |
| Cần tới **một VM cụ thể** để debug trong khi vẫn dùng LB cho traffic chính | Xem log, tắt nginx trên một VM để thử failover |
| Dùng VMSS và cần vào từng instance | Chọn **v2 (Backend pool)** để Portal tự cấp cổng cho mỗi instance |
| Truy cập dịch vụ quản trị của một VM | RDP `3389` trên Windows |

**Không nên dùng khi:**
- **Môi trường thật** (production): mở SSH/RDP ra Internet qua NAT rule là rủi ro lớn (bị dò mật khẩu). Dùng **Azure Bastion** hoặc **Just-In-Time VM access**, hoặc chỉ cho phép IP nguồn của bạn trong NSG.
- Cần **chia tải** → dùng load balancing rule.
- Chỉ cần tắt/bật dịch vụ trên VM → dùng **Run command** (Portal hoặc `az vm run-command invoke`), không cần mở cổng nào.
- Bài lab chỉ yêu cầu "2 web server + cân bằng tải + health probe": **không cần** NAT rule.

**Việc cần nhớ khi tạo:**
1. Chọn **Type = Backend pool (v2)** vì v1 sẽ bị ngừng ngày 30/09/2027.
2. Mỗi VM dùng **cổng frontend khác nhau**; cổng này không được trùng với rule chia tải trên cùng frontend IP.
3. NSG vẫn phải cho phép cổng đó (và nên giới hạn **source IP** là IP của bạn).
4. Với SSH, nên tăng **Idle timeout** để phiên không bị ngắt sau 4 phút.
5. Xong lab nên **xoá rule** hoặc xoá cả resource group.

### So sánh nhanh để chọn

| Câu hỏi | Load balancing rule | Inbound NAT rule |
| --- | --- | --- |
| Muốn chia traffic cho **nhiều VM**? | Có | Không |
| Muốn vào **đúng một VM** cụ thể? | Không (hash chọn VM) | Có |
| Cần health probe? | Có | Không |
| Dùng cho người dùng cuối? | Có | Không, thường là quản trị viên |
| Có rủi ro bảo mật nếu mở cho Internet? | Thấp (chỉ cổng dịch vụ) | **Cao** nếu mở SSH/RDP |
| Bài lab LB hai web server | **Bắt buộc** | Không cần |

---

## Outbound rule (tab Outbound rules → Add an outbound rule)

### Ý nghĩa

- Outbound rule quy định **traffic từ VM trong backend pool đi ra Internet** dùng **Public IP nào** của LB và được cấp **bao nhiêu cổng SNAT**.
- Nó **không** liên quan đến traffic đi vào. Traffic vào do *load-balancing rule* và *inbound NAT rule* xử lý.
- Khi đi ra, địa chỉ nguồn (IP private của VM) bị đổi thành Public IP của LB bằng **SNAT**, mỗi kết nối ra dùng một cặp (IP, cổng) SNAT. Cổng SNAT là tài nguyên **hữu hạn**: mỗi Public IP có khoảng 64.000 cổng, dùng chung cho cả pool.

### Có tự động áp dụng cho 2 VM không?

**Không tự động.** Có hai điều kiện:

1. **Phải tạo outbound rule** (hoặc có cách outbound khác như NAT Gateway). Tạo LB xong mà không tạo rule này thì VM **không ra Internet qua LB**, và `apt update`/`apt install nginx` có thể treo.
2. Outbound rule áp dụng cho **cả backend pool**, không chọn từng VM. Nên khi đã chọn *Backend pool* trong rule, mọi VM nằm trong pool đó (hiện tại và sau này) sẽ dùng rule. Hai VM nginx cùng nằm trong một pool nên cùng áp dụng.

Điều kiện để rule có hiệu lực với một VM (theo chú thích trên panel):

| Điều kiện | Giải thích |
| --- | --- |
| VM phải **nằm trong backend pool** của rule | Chưa gắn NIC vào pool thì chưa có tác dụng |
| Chỉ áp dụng cho **primary IP configuration** của NIC | IP configuration phụ không dùng được |
| VM **không có Public IP riêng** (instance-level public IP) | Nếu VM có Public IP của chính nó thì nó đi ra bằng IP đó, **bỏ qua** outbound rule |
| Subnet **không có NAT Gateway** | NAT Gateway có độ ưu tiên cao hơn outbound rule của LB |

Thứ tự ưu tiên khi nhiều cách cùng tồn tại: **NAT Gateway → Public IP trên VM → outbound rule/LB rule của LB → default outbound access**.

### Liên hệ với ô "Outbound SNAT" trong Load balancing rule

- Trong rule chia tải, ô *Outbound source network address translation (SNAT)* có 2 lựa chọn: **dùng outbound rules (khuyến nghị)** hoặc **default port allocation**.
- Nếu chọn *dùng outbound rules* thì phải **tự tạo outbound rule** ở tab này, nếu không VM không ra Internet qua LB.
- Hai cách này **loại trừ nhau** trên cùng một frontend IP: không dùng đồng thời SNAT mặc định của rule chia tải và outbound rule cho cùng frontend.
- Bạn có thể dùng **cùng một Public IP** cho cả inbound (rule chia tải) và outbound (outbound rule).

### Các ô trên panel

| Ô | Ý nghĩa | Gợi ý cho lab |
| --- | --- | --- |
| **Name** | Tên rule | `outbound-web` |
| **IP version** | IPv4 hoặc IPv6 | IPv4 |
| **Frontend IP address** | Public IP dùng làm địa chỉ nguồn khi đi ra. **Chọn một hoặc nhiều** để có thêm cổng SNAT. Chỉ **Public IP** mới dùng được, không dùng frontend của Internal LB. Báo *Select at least one frontend* nghĩa là chưa chọn | Public IP của LB |
| **Protocol** | **All**, TCP hoặc UDP | All |
| **Idle timeout (minutes)** | Thời gian giữ kết nối ra khi không có dữ liệu. Mặc định 4, tăng được (tối đa 120 phút) | 4 |
| **Enable TCP Reset** | Gửi RST khi hết idle timeout, để hai phía biết kết nối đã đóng | Tuỳ chọn |
| **Backend pool** | Nhóm VM được áp dụng rule | Pool chứa 2 VM nginx |
| **Enable default port allocation (not recommended)** | Để Azure tự cấp số cổng mặc định, ít cổng nên dễ cạn. Khi tick thì các ô cấp phát tay bên dưới bị khoá | Bỏ trống |
| **Choose by** | Cách tự định số cổng SNAT: theo **Allocated outbound ports (per instance)** (số cổng cho mỗi VM), hoặc theo **Maximum number of backend instances** (số VM tối đa, Azure tự chia) | Theo ports per instance |
| **Available frontend ports** | Tổng số cổng SNAT có sẵn = số frontend IP × khoảng 64.000. Hiện **0** khi chưa chọn frontend IP | Tự cập nhật |
| **Allocated outbound ports (per instance)** | Số cổng cấp cho mỗi VM (bội số của 8). Tổng không được vượt *Available frontend ports* | Ví dụ 1000 |
| **Maximum number of backend instances** | Số VM tối đa trong pool mà bạn dự kiến, dùng để tính số cổng mỗi VM | 2 |

Ví dụ tính: 1 Public IP ≈ 64.000 cổng. Pool tối đa 2 VM, mỗi VM 1.000 cổng thì dùng 2.000 cổng, còn dư nhiều. Nếu cần chắc chắn không cạn cổng khi mở rộng, đặt *Maximum number of backend instances* đúng với số VM bạn sẽ có.

### Khi nào cần outbound rule

| Tình huống | Làm gì |
| --- | --- |
| Lab, VM trong pool cần `apt update`, tải gói, gọi API ngoài | Tạo outbound rule (hoặc NAT Gateway) |
| VM chỉ nhận traffic vào, không bao giờ gọi ra ngoài | Không bắt buộc, nhưng nên có nếu cần cài đặt hoặc cập nhật |
| Cần **IP outbound cố định** để đối tác whitelist | Outbound rule với Public IP static, hoặc tốt hơn là NAT Gateway |
| Nhiều VM, nhiều kết nối ra đồng thời (dễ cạn SNAT) | **NAT Gateway** (khuyến nghị) hoặc thêm nhiều Public IP vào outbound rule |
| Subnet đã có NAT Gateway | Không cần outbound rule của LB |

> Bài lab 2 nginx: cài nginx bằng `apt` cần outbound. Hoặc tạo outbound rule trong lúc tạo LB, hoặc dùng **cloud-init** nhưng nó vẫn cần outbound để tải gói, hoặc gắn tạm Public IP cho VM, hoặc dùng image đã có nginx.

### Kiểm tra sau khi tạo

- Trên VM: `curl -s ifconfig.me` (hoặc `curl -s https://api.ipify.org`) phải trả về **Public IP của LB** (nếu dùng outbound rule với IP đó).
- Trên LB, xem metric **SNAT Connection Count**, **Used SNAT Ports** và **Allocated SNAT Ports** để phát hiện cạn cổng.
- Nếu `curl` ra ngoài bị timeout: kiểm tra rule có nằm đúng backend pool, VM có Public IP riêng gây xung đột không, và NSG có chặn outbound không (mặc định NSG cho phép outbound Internet).

---

# Azure NAT Gateway

> Tổng hợp từ kiến thức về Azure, chưa đối chiếu tài liệu chính thức. Giá, giới hạn và tính năng của SKU mới (StandardV2) thay đổi nhanh, hãy kiểm tra lại trước khi dùng cho việc thật.

## Tổng quan

- **NAT Gateway** là dịch vụ **SNAT outbound** được Azure quản lý hoàn toàn: VM trong subnet đi ra Internet bằng **Public IP của NAT Gateway** thay vì IP riêng hoặc IP ngẫu nhiên.
- Chỉ xử lý traffic **đi ra** (outbound). **Không** cho Internet kết nối **vào** VM.
- Gắn vào **subnet**: mọi VM, VMSS trong subnet tự dùng, không cấu hình gì thêm trên từng VM.
- Không cần route table, không cần thiết bị trung gian, không cần reboot VM.
- Giải quyết ba vấn đề: (1) **IP outbound cố định, dự đoán được** (để đối tác whitelist), (2) **cạn cổng SNAT**, (3) cách outbound **khuyến nghị** thay cho *default outbound access* đang bị loại bỏ.

```
VM1, VM2 (subnet) ──► NAT Gateway ──► Public IP / Prefix ──► Internet
                                ▲
                      (chỉ trả lời cho kết nối do VM tự khởi tạo)
```

## Cách hoạt động

- **SNAT (Source NAT):** đổi địa chỉ nguồn (IP private) thành Public IP của NAT Gateway, kèm một **cổng SNAT** riêng cho mỗi kết nối. Gói trả về được dịch ngược về đúng VM.
- **Cấp cổng động theo nhu cầu (on-demand):** không chia trước cố định cho từng VM. Mọi VM trong subnet **dùng chung kho cổng**, VM nào cần thì lấy. Đây là điểm khác biệt chính với outbound rule của LB (phải chia trước theo số instance).
- Mỗi Public IP có khoảng **64.512 cổng SNAT** (cho mỗi giao thức TCP và UDP).
- Một cổng SNAT có thể **dùng lại cho nhiều đích khác nhau** (khác IP đích hoặc cổng đích), nên số kết nối đồng thời thật sự tới nhiều đích lớn hơn nhiều so với số cổng.
- Chỉ có **TCP và UDP**. **ICMP không được hỗ trợ**, không ping ra ngoài qua NAT Gateway để kiểm tra.
- **Idle timeout** của kết nối: mặc định **4 phút**, chỉnh được **4 đến 120 phút**. Hết timeout, nếu có gói tin tới kết nối đã mất thì nhận RST.
- Chỉ áp dụng cho traffic **đi Internet**. Traffic nội bộ (cùng VNet, VNet peering, VPN/ExpressRoute), Service Endpoint và Private Endpoint **không đi qua** NAT Gateway.

## SKU

| | Standard | StandardV2 |
| --- | --- | --- |
| Zone | **Không zone** (Azure tự chọn) hoặc **zonal** (ghim một zone) | **Zone-redundant** (tự trải mọi zone) |
| Public IP đi kèm | Public IP **Standard** | Public IP **StandardV2** |
| IPv6 | Không | **Có** |
| Throughput | Thấp hơn | Cao hơn (khoảng gấp đôi) |
| Tối đa public IP | 16 | 16 |
| Phù hợp | Phần lớn lab và workload thường | Cần chịu lỗi zone, IPv6, throughput lớn |

> Basic Public IP **không** dùng được với NAT Gateway. Trộn SKU là lỗi hay gặp.

## Địa chỉ IP outbound

- Có thể gắn **Public IP** (Standard, Static) và/hoặc **Public IP Prefix** (dải liên tiếp, ví dụ `/28` = 16 IP).
- **Tối đa 16 Public IP** cho một NAT Gateway.
- Công thức: tổng cổng SNAT ≈ **số IP × 64.512**. Ví dụ 16 IP ≈ **1.032.192 cổng**.
- Dùng **Prefix** khi đối tác muốn whitelist cả một dải thay vì từng IP.
- IP phải **cùng zone** với NAT Gateway nếu NAT Gateway là zonal.
- Public IP của NAT Gateway **khác** với Public IP của Load Balancer. Khách thấy IP của LB khi vào, nhưng server đối tác thấy IP của NAT Gateway khi VM gọi ra.

## Phạm vi và kết nối

| Quy tắc | Chi tiết |
| --- | --- |
| Gắn theo **subnet** | Một subnet chỉ gắn được **một** NAT Gateway |
| Một NAT Gateway dùng cho **nhiều subnet** | Được, nhưng phải **cùng một VNet** |
| NAT Gateway **không trải nhiều VNet** | Mỗi VNet cần NAT Gateway riêng |
| **GatewaySubnet** (VPN/ExpressRoute Gateway) | **Không** gắn được |
| Subnet có tài nguyên **Basic SKU** (Basic LB, Basic Public IP) | Không dùng chung được |
| **AzureFirewallSubnet** | Gắn được, để firewall có thêm cổng SNAT |
| Đã có NAT Gateway | Áp dụng ngay cho VM hiện có, kết nối ra đang chạy có thể bị ngắt |

## Thứ tự ưu tiên outbound

Khi một VM có nhiều đường ra, đường được chọn là:

1. **NAT Gateway** gắn vào subnet.
2. **Public IP gắn trực tiếp vào VM** (instance-level).
3. **Outbound rule của Load Balancer**.
4. **Default outbound access** (IP ngẫu nhiên, đang bị loại bỏ, nên VNet mới thường mặc định là **private subnet**).

Nếu có **UDR `0.0.0.0/0`** trỏ về firewall/NVA thì traffic đi theo route đó, không qua NAT Gateway.

## Làm việc cùng Load Balancer

- **Inbound** (client → VM) qua Load Balancer, **outbound** (VM → Internet) qua NAT Gateway. Hai việc độc lập, dùng chung được.
- Khi subnet có NAT Gateway, **outbound rule của LB** và SNAT mặc định của rule chia tải **không còn tác dụng** cho subnet đó. Có thể bỏ outbound rule cho gọn.
- Vì vậy với bài lab 2 nginx, **NAT Gateway thay cho outbound rule** (nhưng tốn thêm tiền).

## So sánh các cách outbound

| | NAT Gateway | LB outbound rule | Public IP trên VM | Azure Firewall | Default outbound |
| --- | --- | --- | --- | --- | --- |
| IP cố định | Có | Có | Có (mỗi VM một IP) | Có | **Không** |
| Cấp cổng | **Động**, dùng chung | **Chia trước** theo pool | Đủ cho một VM | Theo firewall | Ít, không đảm bảo |
| Nguy cơ cạn cổng | Thấp | **Cao** nếu pool lớn | Thấp | Thấp | Cao |
| Lọc theo FQDN, kiểm tra traffic | Không | Không | Không | **Có** | Không |
| Cho phép inbound | Không | Không | **Có** (rủi ro) | Qua DNAT | Không |
| Cấu hình | Gắn subnet | Tạo rule + pool | Gắn từng VM | UDR + firewall | Tự động |
| Chi phí | Trung bình | Thấp | IP/VM | Cao | Miễn phí |
| Khuyến nghị | **Có** | Chấp nhận được | Lab | Doanh nghiệp | Không |

## Chi phí (tham khảo)

| Khoản | Mức tham khảo |
| --- | --- |
| NAT Gateway Standard | khoảng **$0.045/giờ** (khoảng $32/tháng) |
| Dữ liệu xử lý | khoảng **$0.045/GB** |
| Public IP Standard | khoảng $0.005/giờ |

- Tính tiền **ngay khi tạo**, kể cả không có traffic.
- Với lab ngắn (2 giờ) tốn khoảng $0.1; để quên một tháng thêm **khoảng $35 đến $40**.
- Xong lab nên **xoá cả resource group** (hoặc gỡ NAT Gateway khỏi subnet rồi xoá).

## Tạo NAT Gateway

**Trên Portal:** *NAT gateways → Create*, rồi điền các tab:

| Tab | Ô | Ý nghĩa |
| --- | --- | --- |
| Basics | Name, Region, SKU | Tên, region (cùng VNet), SKU |
| Basics | TCP idle timeout | 4 đến 120 phút (mặc định 4) |
| Basics | Availability zone | No zone / zone cụ thể (Standard) |
| Outbound IP | Public IP addresses / Prefixes | Chọn hoặc tạo Public IP, prefix |
| Networking | Virtual network, Subnets | Chọn VNet và subnet muốn dùng |

**Bằng Azure CLI** (hỏi xác nhận và kiểm tra subscription trước khi chạy):

```powershell
$rg = "rg-lb-lab"

# 1. Public IP Standard cho NAT Gateway
az network public-ip create -g $rg -n pip-nat --sku Standard --allocation-method Static

# 2. Tạo NAT Gateway
az network nat gateway create -g $rg -n natgw-web `
  --public-ip-addresses pip-nat --idle-timeout 10

# 3. Gắn vào subnet
az network vnet subnet update -g $rg --vnet-name vnet-lb -n snet-web `
  --nat-gateway natgw-web

# 4. Kiểm tra (chạy trên VM): phải ra IP của pip-nat
#    curl -s ifconfig.me
az network public-ip show -g $rg -n pip-nat --query ipAddress -o tsv

# 5. Gỡ khỏi subnet khi xong
az network vnet subnet update -g $rg --vnet-name vnet-lb -n snet-web --remove natGateway
```

## Liên hệ với Private subnet

- Khi bật **Private subnet** (không có default outbound), VM **không ra Internet** cho đến khi bạn cấu hình outbound rõ ràng.
- **NAT Gateway là cách được khuyến nghị** để cấp lại outbound cho private subnet.
- Sau khi đổi trạng thái subnet, VM đang chạy cần **Stop (deallocate) rồi Start** mới có hiệu lực.

## Giám sát (Azure Monitor)

| Metric | Ý nghĩa |
| --- | --- |
| **Total SNAT Connection Count** | Tổng số kết nối SNAT, tách theo trạng thái (Failed, Successful...) |
| **Dropped Packets** | Gói bị loại (nguyên nhân thường là cạn cổng SNAT) |
| **Bytes / Packets** | Lưu lượng đi qua |
| **Datapath Availability** | Mức sẵn sàng của đường dữ liệu |

Cảnh báo nên đặt: **kết nối SNAT failed tăng** hoặc **dropped packets > 0**.

## Xử lý sự cố

**Không ra Internet được:**
1. Đã **gắn NAT Gateway vào đúng subnet** chưa (xem tab *Subnets* của NAT Gateway)?
2. Public IP của NAT Gateway là **Standard** và **đã gắn**?
3. Subnet có tài nguyên **Basic SKU** không?
4. **NSG** hoặc **UDR** có chặn outbound không (UDR `0.0.0.0/0` về firewall bỏ qua NAT Gateway)?
5. VM có **DNS** phân giải được không? `curl -v` để thấy lỗi cụ thể.
6. Đang dùng **ping** để kiểm tra? ICMP không hoạt động qua NAT Gateway, hãy dùng `curl` hoặc `Test-NetConnection -Port 443`.

**Kết nối ra chập chờn, timeout hoặc bị ngắt:**
- **Cạn cổng SNAT:** nhiều kết nối ra đồng thời đến **cùng một IP:port đích**. Cách xử lý: thêm Public IP, dùng **connection pooling / keep-alive**, đừng mở kết nối mới cho mỗi request, thêm **retry với backoff**.
- **Idle timeout** ngắt kết nối nhàn rỗi: tăng timeout hoặc bật **TCP keep-alive** trong ứng dụng.
- Nhiều VM cùng gọi một dịch vụ giới hạn theo IP (ví dụ API có rate limit): tất cả cùng dùng **chung IP** của NAT Gateway nên cùng chạm giới hạn.

## Hạn chế cần nhớ

- Chỉ **outbound**: không cho Internet kết nối vào VM (muốn inbound dùng **Load Balancer**, **Public IP**, **Application Gateway**...).
- **Không** hỗ trợ ICMP.
- **Một NAT Gateway chỉ trong một VNet**; **một subnet chỉ một NAT Gateway**.
- Không gắn vào **GatewaySubnet**.
- Không dùng chung với tài nguyên **Basic SKU**.
- **Standard** không tự chịu lỗi zone nếu zonal (cần StandardV2 hoặc thiết kế nhiều NAT Gateway theo zone).
- Không lọc theo tên miền (FQDN): cần lọc thì dùng **Azure Firewall**.
- Không tự chọn được IP cụ thể cho từng VM: mọi VM trong subnet cùng ra bằng chung nhóm IP.

## Chọn nhanh

| Nhu cầu | Chọn |
| --- | --- |
| VM cần ra Internet ổn định, IP cố định | **NAT Gateway** |
| Nhiều VM, nhiều kết nối ra đồng thời | **NAT Gateway** (thêm IP khi cần) |
| Cần lọc outbound theo domain, kiểm tra traffic | **Azure Firewall** (có thể kết hợp NAT Gateway ở AzureFirewallSubnet để thêm cổng) |
| Chỉ lab ngắn, tiết kiệm | Public IP trên VM hoặc outbound rule của LB |
| Cần cho Internet vào VM | Không phải NAT Gateway: dùng **LB / App Gateway / Public IP** |
| Dùng AKS | Chọn outbound type dùng **NAT Gateway** |

## Tóm tắt nhanh

- NAT Gateway = **SNAT outbound được quản lý**, gắn theo **subnet**, **chỉ đi ra**.
- Mỗi Public IP có khoảng **64.512 cổng**, tối đa **16 IP**; cổng được cấp **động và dùng chung**.
- **Ưu tiên cao nhất** trong các cách outbound, thay cho outbound rule của LB và default outbound.
- Cần **Public IP Standard** và **không** dùng chung với tài nguyên Basic.
- Idle timeout 4 đến 120 phút, **không ICMP**, không lọc FQDN.
- Có chi phí **theo giờ và theo GB** ngay khi tạo, xong lab nhớ xoá.

---

# Lab: VPN Site-to-Site giữa 2 VNet (vnet-app-1 ↔ vnet-app-2)

> Hướng dẫn thao tác trên **Azure Portal (GUI)**. Tên menu và thứ tự ô trên Portal có thể thay đổi nhẹ theo thời gian, nhưng các giá trị cần điền thì giữ nguyên. Tôi viết từ kiến thức sẵn có, chưa chạy thử trên subscription của bạn.

## 0. Tổng quan

### Mục tiêu

1. Nối 2 VNet bằng **VPN Site-to-Site (IPsec/IKEv2)**, mỗi bên là một **VPN Gateway**. Mỗi VNet đóng vai một "site" của bên kia.
2. Đặt 1 VM Linux trong mỗi VNet.
3. Dùng **NSG** để áp dụng chính sách:
   - **app-1 → app-2:** chỉ được **SSH (TCP 22)**.
   - **app-2 → app-1:** chỉ được **HTTPS (TCP 443)** vào nginx.
   - Mọi thứ khác giữa hai VM đều bị chặn.

### Sơ đồ

```
          vnet-app-1 (192.168.100.0/24)                         vnet-app-2 (192.168.200.0/24)
 ┌────────────────────────────────────────┐          ┌────────────────────────────────────────┐
 │ snet-app 192.168.100.0/25              │          │ snet-app 192.168.200.0/25              │
 │   vm-app-1  192.168.100.4  (nginx 443) │          │   vm-app-2  192.168.200.4              │
 │   NSG: nsg-app-1                       │          │   NSG: nsg-app-2                       │
 │ GatewaySubnet 192.168.100.224/27       │          │ GatewaySubnet 192.168.200.224/27       │
 │   vgw-app-1 (Public IP A) ═════════ IPsec/IKEv2 (S2S) ═════════ vgw-app-2 (Public IP B)   │
 └────────────────────────────────────────┘          └────────────────────────────────────────┘
   lng-app-2 = "site" 192.168.200.0/24 @ IP B           lng-app-1 = "site" 192.168.100.0/24 @ IP A
```

### Bảng quy hoạch (điền sẵn, dùng nhất quán xuyên suốt)

| Thành phần | vnet-app-1 | vnet-app-2 |
| --- | --- | --- |
| Address space | `192.168.100.0/24` | `192.168.200.0/24` |
| Subnet workload `snet-app` | `192.168.100.0/25` | `192.168.200.0/25` |
| **GatewaySubnet** (tên bắt buộc) | `192.168.100.224/27` | `192.168.200.224/27` |
| VPN Gateway | `vgw-app-1` | `vgw-app-2` |
| Public IP của gateway | `pip-vgw-app-1` | `pip-vgw-app-2` |
| Local network gateway (đại diện cho bên kia) | `lng-app-2` | `lng-app-1` |
| Connection | `cn-app1-to-app2` | `cn-app2-to-app1` |
| VM | `vm-app-1` (`192.168.100.4`, có Public IP để SSH từ ngoài) | `vm-app-2` (`192.168.200.4`, **không** Public IP) |
| NSG gắn vào `snet-app` | `nsg-app-1` | `nsg-app-2` |
| Resource group | `rg-vpn-lab` (dùng chung) | |

> Hai address space **không được trùng nhau** và cũng không được trùng với mạng ở phía bên kia (ví dụ mạng nhà bạn). `192.168.100.0/24` và `192.168.200.0/24` hợp lệ.

### Chi phí (tham khảo, đối chiếu trang giá Azure)

| Khoản | Mức tham khảo |
| --- | --- |
| VPN Gateway `VpnGw1` / `VpnGw1AZ` | khoảng $0.19 đến $0.27/giờ **mỗi gateway** (khoảng $140 đến $200/tháng) |
| Public IP Standard | khoảng $0.005/giờ mỗi IP (có 3 IP: 2 gateway + 1 VM) |
| 2 VM nhỏ | vài cent/giờ |
| Dữ liệu đi qua VPN | tính phí egress giữa các VNet theo GB |

- **2 gateway tính tiền liên tục ngay từ khi tạo**, cả khi không có traffic. Làm lab 3 đến 4 giờ khoảng **$2 đến $3**. **Để quên một tháng có thể mất $300 hoặc hơn.**
- **Xong lab phải xoá cả resource group `rg-vpn-lab`** (xoá gateway mất 10 đến 20 phút).
- Gateway mất **30 đến 45 phút** để tạo. Tận dụng thời gian chờ để tạo VM và NSG (xem thứ tự bên dưới).

### Thứ tự làm (tối ưu thời gian chờ)

```
1. Resource group
2. VNet 1 + VNet 2 (kèm GatewaySubnet)
3. Tạo VPN Gateway 1 và 2 (làm song song, 2 tab trình duyệt) ──► chờ 30–45 phút
   │   trong lúc chờ:
   ├── 4. Tạo VM 1 và VM 2
   ├── 5. Tạo NSG 1 và NSG 2, thêm rule, gắn vào subnet
   └── 6. Cài nginx + HTTPS trên vm-app-1
7. Lấy Public IP của 2 gateway
8. Tạo Local network gateway (2 cái)
9. Tạo Connection (2 chiều, cùng shared key)
10. Kiểm tra: tunnel Connected → test SSH và HTTPS → test các luồng bị chặn
11. Dọn dẹp: xoá resource group
```

### Chọn region

- Chọn **một region cho cả hai VNet** (đơn giản, tránh phí egress liên region). Ví dụ **Southeast Asia** hoặc **Indonesia Central**.
- Nếu Portal báo SKU gateway không khả dụng ở region đó, hãy chọn region khác (SKU `AZ` cần region có Availability Zones).

---

## 1. Tạo Resource group

1. Portal → tìm **Resource groups** → **Create**.
2. Điền:

| Ô | Giá trị |
| --- | --- |
| Subscription | Subscription lab của bạn (kiểm tra kỹ đúng subscription) |
| Resource group | `rg-vpn-lab` |
| Region | Region đã chọn |

3. **Review + create → Create**.

---

## 2. Tạo VNet và GatewaySubnet

### 2.1. Tạo `vnet-app-1`

1. Portal → **Virtual networks** → **Create**.
2. Tab **Basics**:

| Ô | Giá trị |
| --- | --- |
| Resource group | `rg-vpn-lab` |
| Virtual network name | `vnet-app-1` |
| Region | Region đã chọn |

3. Tab **Security**: để mặc định (không bật Bastion, Firewall, DDoS).
4. Tab **IP addresses**:
   - Xoá address space mặc định (thường là `10.0.0.0/16`) và subnet `default`.
   - **Add an IPv4 address space**: `192.168.100.0/24`.
   - **+ Add a subnet** (subnet workload):

| Ô | Giá trị |
| --- | --- |
| Subnet purpose | **Default** |
| Name | `snet-app` |
| Starting address | `192.168.100.0` |
| Size | `/25` (128 địa chỉ) |

   - **+ Add a subnet** lần nữa (subnet cho gateway):

| Ô | Giá trị |
| --- | --- |
| Subnet purpose | **Virtual Network Gateway** |
| Name | `GatewaySubnet` (Portal tự điền, **không đổi tên**) |
| Starting address | `192.168.100.224` |
| Size | `/27` |

5. **Review + create → Create**.

> **Vì sao GatewaySubnet là /27:** Microsoft khuyến nghị `/27` hoặc lớn hơn để gateway có đủ địa chỉ và hỗ trợ cấu hình mở rộng sau này. Tên phải đúng `GatewaySubnet`. **Không gắn NSG và route table lên GatewaySubnet.**
>
> `snet-app` là `/25` (192.168.100.0 đến .127) và `GatewaySubnet` là `/27` (192.168.100.224 đến .255) **không chồng nhau**.
>
> Nếu Portal của bạn không có ô *Subnet purpose*, tạo subnet thường rồi **đặt tên đúng `GatewaySubnet`**.

### 2.2. Tạo `vnet-app-2`

Làm lại y hệt, đổi:

| Ô | Giá trị |
| --- | --- |
| Virtual network name | `vnet-app-2` |
| Address space | `192.168.200.0/24` |
| `snet-app` | `192.168.200.0/25` |
| `GatewaySubnet` | `192.168.200.224/27` |

---

## 3. Tạo VPN Gateway (làm song song cho cả 2 VNet)

> Bước này **chạy ngầm 30 đến 45 phút**. Mở 2 tab trình duyệt, tạo `vgw-app-1` và `vgw-app-2` cùng lúc, rồi qua phần 4 làm tiếp.

### 3.1. Tạo `vgw-app-1`

1. Portal → **Virtual network gateways** → **Create**.
2. Tab **Basics**:

| Ô | Giá trị | Giải thích |
| --- | --- | --- |
| Subscription / Resource group | `rg-vpn-lab` | |
| Name | `vgw-app-1` | |
| Region | **Cùng region với `vnet-app-1`** | Gateway phải cùng region với VNet, ô VNet chỉ liệt kê VNet đúng region |
| Gateway type | **VPN** | Không chọn ExpressRoute |
| SKU | **VpnGw1AZ** (hoặc **VpnGw1** nếu region không có zone) | **Không chọn Basic** (không hỗ trợ IKEv2 đầy đủ và đang bị loại bỏ) |
| Generation | **Generation1** | |
| Virtual network | `vnet-app-1` | Phải có `GatewaySubnet` |
| Gateway subnet address range | Tự hiện `192.168.100.224/27` | Nếu thấy cảnh báo, kiểm tra tên `GatewaySubnet` |
| Public IP address type | **Standard** | |
| Public IP address | **Create new** → `pip-vgw-app-1` | |
| Enable active-active mode | **Disabled** | Lab không cần |
| Configure BGP | **Disabled** | Dùng route tĩnh qua LNG |

3. **Review + create → Create**.

### 3.2. Tạo `vgw-app-2`

Làm lại y hệt: Name `vgw-app-2`, VNet `vnet-app-2`, Public IP `pip-vgw-app-2`, **cùng SKU và Generation** với gateway 1.

> Hai gateway phải **cùng loại (VPN)** và nên dùng **cùng SKU**. Nếu SKU khác nhau, kết nối vẫn lên nhưng băng thông bị giới hạn theo SKU thấp hơn.

---

## 4. Tạo 2 VM Linux (trong lúc chờ gateway)

### 4.1. `vm-app-1` (có Public IP để SSH từ máy bạn)

1. Portal → **Virtual machines → Create → Azure virtual machine**.
2. Tab **Basics**:

| Ô | Giá trị |
| --- | --- |
| Resource group | `rg-vpn-lab` |
| Virtual machine name | `vm-app-1` |
| Region | Cùng region với `vnet-app-1` |
| Availability options | No infrastructure redundancy required |
| Image | **Ubuntu Server 24.04 LTS** |
| Size | Loại nhỏ rẻ nhất có sẵn (B1s, B2ats v2...) |
| Authentication type | **Password** (đơn giản cho lab) hoặc SSH public key |
| Username | `azureuser` |
| Password | Mật khẩu mạnh, **tự đặt và tự lưu**, đừng dán vào chat |
| Public inbound ports | **None** (NSG sẽ quản lý ở phần 5) |

3. Tab **Networking**:

| Ô | Giá trị |
| --- | --- |
| Virtual network | `vnet-app-1` |
| Subnet | `snet-app (192.168.100.0/25)` |
| Public IP | **Create new** → `pip-vm-app-1` (SKU Standard) |
| NIC network security group | **None** (ta gắn NSG vào subnet) |
| Delete public IP and NIC when VM is deleted | Tích |

4. Các tab còn lại giữ mặc định → **Review + create → Create**.

### 4.2. `vm-app-2` (không Public IP)

Làm tương tự, đổi:

| Ô | Giá trị |
| --- | --- |
| Virtual machine name | `vm-app-2` |
| Virtual network | `vnet-app-2` |
| Subnet | `snet-app (192.168.200.0/25)` |
| **Public IP** | **None** |
| NIC network security group | None |

> Cố tình **không cấp Public IP** cho `vm-app-2`: bạn chỉ vào được nó **từ `vm-app-1` qua đường VPN**. Đó cũng chính là bài kiểm tra "app-1 ssh đến app-2".

### 4.3. Đặt IP private cố định (static) cho cả hai VM

NSG sẽ dùng IP cụ thể, nên cần cố định để IP không đổi.

1. VM → **Networking → Network settings** → bấm vào tên **Network interface**.
2. **Settings → IP configurations** → bấm `ipconfig1`.
3. **Assignment: Static**, giữ nguyên IP đang có (thường `192.168.100.4` và `192.168.200.4`) → **Save**.

Ghi lại IP thật của hai VM. Phần dưới dùng `192.168.100.4` (app-1) và `192.168.200.4` (app-2). **Nếu IP của bạn khác thì thay vào đúng chỗ.**

---

## 5. Tạo NSG và rule (trong lúc chờ gateway)

### 5.1. Vì sao phải có rule Deny rõ ràng

Mỗi NSG có sẵn các rule mặc định **không xoá được**:

| Rule mặc định | Priority | Ảnh hưởng |
| --- | --- | --- |
| `AllowVnetInBound` | 65000 | Cho **mọi traffic vào** từ service tag `VirtualNetwork` |
| `AllowVnetOutBound` | 65000 | Cho **mọi traffic ra** tới `VirtualNetwork` |
| `AllowInternetOutBound` | 65001 | Cho ra Internet |
| `DenyAllInBound` / `DenyAllOutBound` | 65500 | Chặn phần còn lại |

> **Điểm dễ sai nhất của bài này:** service tag `VirtualNetwork` **bao gồm cả address space của mạng được nối qua VPN gateway** (tức là `192.168.200.0/24` khi nhìn từ vnet-app-1). Nghĩa là **nếu bạn chỉ thêm rule Allow thì hai VM vẫn nói chuyện được mọi cổng**, vì rule mặc định 65000 đã cho phép. Phải thêm **rule Deny có priority nhỏ hơn 65000** (ví dụ 4000 hoặc 4096) để chặn phần còn lại.

NSG đánh giá theo **priority từ nhỏ đến lớn**, gặp rule khớp đầu tiên thì dừng. NSG là **stateful**: cho phép chiều đi thì gói trả lời tự được cho phép, không cần rule cho chiều về.

### 5.2. Chính sách cần đạt

| Luồng | Cho phép? | Rule thực hiện |
| --- | --- | --- |
| app-1 → app-2, **TCP 22** | **Có** | `nsg-app-1` outbound Allow + `nsg-app-2` inbound Allow |
| app-2 → app-1, **TCP 443** | **Có** | `nsg-app-2` outbound Allow + `nsg-app-1` inbound Allow |
| app-1 → app-2, cổng khác (kể cả ping) | Không | Deny outbound ở app-1 và Deny inbound ở app-2 |
| app-2 → app-1, cổng khác (kể cả SSH, HTTP 80, ping) | Không | Deny outbound ở app-2 và Deny inbound ở app-1 |
| Máy bạn → `vm-app-1` SSH | Có (chỉ IP của bạn) | `nsg-app-1` inbound Allow SSH từ IP của bạn |

Trước khi tạo rule, xem IP public của máy bạn:

```powershell
curl.exe -s ifconfig.me
```

### 5.3. Tạo `nsg-app-1`

1. Portal → **Network security groups → Create**.
2. Resource group `rg-vpn-lab`, Name `nsg-app-1`, Region cùng region `vnet-app-1` → **Review + create → Create**.
3. Mở `nsg-app-1` → **Settings → Inbound security rules → + Add** để thêm lần lượt:

**Inbound rules của `nsg-app-1`:**

| Priority | Name | Source | Source IP / CIDR | Source port | Destination | Dest IP | Service | Dest port | Protocol | Action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **100** | `Allow-SSH-From-Admin` | IP Addresses | `<IP-public-của-bạn>/32` | `*` | IP Addresses | `192.168.100.4` | Custom | `22` | TCP | **Allow** |
| **110** | `Allow-HTTPS-From-App2` | IP Addresses | `192.168.200.4/32` | `*` | IP Addresses | `192.168.100.4` | Custom | `443` | TCP | **Allow** |
| **4096** | `Deny-All-Inbound` | Any | | `*` | Any | | Custom | `*` | Any | **Deny** |

4. **Settings → Outbound security rules → + Add:**

**Outbound rules của `nsg-app-1`:**

| Priority | Name | Source | Source IP | Source port | Destination | Dest IP | Service | Dest port | Protocol | Action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **100** | `Allow-SSH-To-App2` | IP Addresses | `192.168.100.4/32` | `*` | IP Addresses | `192.168.200.4/32` | Custom | `22` | TCP | **Allow** |
| **4000** | `Deny-To-App2-Subnet` | Any | | `*` | IP Addresses | `192.168.200.0/24` | Custom | `*` | Any | **Deny** |

> Outbound **không** đặt Deny-All, vì `vm-app-1` cần ra Internet để `apt install nginx` (qua rule mặc định `AllowInternetOutBound`). Chỉ chặn riêng hướng sang `192.168.200.0/24`.

5. **Settings → Subnets → + Associate**: Virtual network `vnet-app-1`, Subnet `snet-app` → **OK**.

> **Không** gắn NSG này vào `GatewaySubnet`.

### 5.4. Tạo `nsg-app-2`

Tạo `nsg-app-2` (region `vnet-app-2`) và thêm rule:

**Inbound rules của `nsg-app-2`:**

| Priority | Name | Source | Source IP / CIDR | Source port | Destination | Dest IP | Service | Dest port | Protocol | Action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **100** | `Allow-SSH-From-App1` | IP Addresses | `192.168.100.4/32` | `*` | IP Addresses | `192.168.200.4` | Custom | `22` | TCP | **Allow** |
| **4096** | `Deny-All-Inbound` | Any | | `*` | Any | | Custom | `*` | Any | **Deny** |

**Outbound rules của `nsg-app-2`:**

| Priority | Name | Source | Source IP | Source port | Destination | Dest IP | Service | Dest port | Protocol | Action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **100** | `Allow-HTTPS-To-App1` | IP Addresses | `192.168.200.4/32` | `*` | IP Addresses | `192.168.100.4/32` | Custom | `443` | TCP | **Allow** |
| **4000** | `Deny-To-App1-Subnet` | Any | | `*` | IP Addresses | `192.168.100.0/24` | Custom | `*` | Any | **Deny** |

Gắn vào subnet: **Settings → Subnets → + Associate** → `vnet-app-2` / `snet-app`.

### 5.5. Tóm tắt ma trận cuối cùng

| Từ → Đến | Cổng | Kết quả | Lý do |
| --- | --- | --- | --- |
| Máy bạn → vm-app-1 | 22 | **Cho phép** | `nsg-app-1` in-100 |
| vm-app-1 → vm-app-2 | 22 | **Cho phép** | app-1 out-100 + app-2 in-100 |
| vm-app-1 → vm-app-2 | 443, 80, ping, ... | Chặn | app-1 out-4000 (và app-2 in-4096) |
| vm-app-2 → vm-app-1 | 443 | **Cho phép** | app-2 out-100 + app-1 in-110 |
| vm-app-2 → vm-app-1 | 22, 80, ping, ... | Chặn | app-2 out-4000 (và app-1 in-4096) |
| Máy bạn → vm-app-2 | bất kỳ | Chặn | Không có Public IP, và in-4096 |

---

## 6. Cài nginx với HTTPS trên `vm-app-1`

1. SSH vào `vm-app-1` từ máy bạn (lấy `pip-vm-app-1` ở Overview của VM):

```powershell
ssh azureuser@<pip-vm-app-1>
```

2. Cài nginx và tạo chứng chỉ tự ký (self-signed):

```bash
sudo apt update
sudo apt install -y nginx

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/nginx-selfsigned.key \
  -out /etc/ssl/certs/nginx-selfsigned.crt \
  -subj "/CN=vm-app-1"
```

3. Cấu hình nginx nghe cổng 443:

```bash
sudo tee /etc/nginx/conf.d/https.conf > /dev/null <<'NGINX'
server {
    listen 443 ssl;
    server_name _;
    ssl_certificate     /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    root /var/www/html;
    index index.html;
}
NGINX

echo "Hello from vm-app-1 over HTTPS" | sudo tee /var/www/html/index.html
sudo nginx -t && sudo systemctl reload nginx
```

4. Kiểm tra tại chỗ:

```bash
curl -k -s https://localhost
sudo ss -tlnp | grep -E ':(80|443)\b'
```

Kết quả phải in `Hello from vm-app-1 over HTTPS` và thấy nginx nghe cả 80 và 443.

> Nginx **vẫn nghe cổng 80**, nhưng NSG chỉ cho 443 từ app-2. Việc app-2 gọi HTTP 80 bị timeout ở phần kiểm tra sẽ chứng minh rule NSG hoạt động, chứ không phải nginx từ chối.
>
> Ubuntu image của Azure mặc định không bật `ufw`, nên firewall trong hệ điều hành không chặn. Nếu bạn đã bật, nhớ `sudo ufw allow 443/tcp`.

---

## 7. Lấy Public IP của hai gateway

Khi cả hai gateway **Provisioning state = Succeeded** (đợi 30 đến 45 phút):

1. Mở `vgw-app-1` → **Overview** → ghi **Public IP address** (gọi là **IP A**).
2. Mở `vgw-app-2` → **Overview** → ghi **Public IP address** (gọi là **IP B**).

(Có thể xem ở **Public IP addresses** → `pip-vgw-app-1` / `pip-vgw-app-2`.)

---

## 8. Tạo 2 Local network gateway (LNG)

**LNG = "bản mô tả của site bên kia"**: nó cho gateway biết đầu bên kia có Public IP nào và phía sau nó có dải mạng nào.

### 8.1. `lng-app-2` (đại diện cho vnet-app-2, dùng trong kết nối của vgw-app-1)

1. Portal → **Local network gateways → Create**.

| Ô | Giá trị |
| --- | --- |
| Resource group | `rg-vpn-lab` |
| Region | Cùng region với `vgw-app-1` |
| Name | `lng-app-2` |
| Endpoint | **IP address** |
| IP address | **IP B** (Public IP của `vgw-app-2`) |
| Address Space(s) | `192.168.200.0/24` |
| Configure BGP settings | Không tích |

2. **Review + create → Create**.

### 8.2. `lng-app-1` (đại diện cho vnet-app-1, dùng trong kết nối của vgw-app-2)

| Ô | Giá trị |
| --- | --- |
| Name | `lng-app-1` |
| Endpoint | IP address |
| IP address | **IP A** (Public IP của `vgw-app-1`) |
| Address Space(s) | `192.168.100.0/24` |

> Hai điểm dễ nhầm: LNG mang **IP và dải mạng của bên kia**, không phải của chính VNet đó. Nhập sai IP hoặc address space là nguyên nhân phổ biến nhất khiến tunnel không lên.

---

## 9. Tạo 2 Connection (cùng Shared key)

### 9.1. Tạo shared key (PSK)

Tạo một chuỗi ngẫu nhiên dài khoảng 32 ký tự, **lưu riêng ở nơi an toàn**, không ghi vào file trong repo và không dán lên chat:

```powershell
-join ((48..57 + 65..90 + 97..122) | Get-Random -Count 32 | ForEach-Object { [char]$_ })
```

> **Cả hai connection phải dùng đúng cùng một key.** Sai một ký tự là tunnel không lên.

### 9.2. Connection 1: `cn-app1-to-app2`

1. Mở `vgw-app-1` → **Settings → Connections → + Add**.

| Ô | Giá trị |
| --- | --- |
| Connection type | **Site-to-site (IPsec)** |
| Name | `cn-app1-to-app2` |
| Region | Cùng region với `vgw-app-1` |
| Virtual network gateway | `vgw-app-1` |
| Local network gateway | `lng-app-2` |
| Shared key (PSK) | Chuỗi bạn vừa tạo |
| IKE Protocol | **IKEv2** |
| Use Azure Private IP Address | Không tích |
| Enable BGP | Không tích |
| IPsec / IKE policy | **Default** |
| Use policy based traffic selector | **Disable** |
| DPD timeout (seconds) | `45` |
| Connection Mode | **Default** |

2. **Review + create → Create**.

### 9.3. Connection 2: `cn-app2-to-app1`

1. Mở `vgw-app-2` → **Connections → + Add**.

| Ô | Giá trị |
| --- | --- |
| Connection type | **Site-to-site (IPsec)** |
| Name | `cn-app2-to-app1` |
| Virtual network gateway | `vgw-app-2` |
| Local network gateway | `lng-app-1` |
| Shared key (PSK) | **Đúng key ở connection 1** |
| IKE Protocol | **IKEv2** |
| Các ô còn lại | Giống connection 1 |

2. **Review + create → Create**.

---

## 10. Kiểm tra tunnel

### 10.1. Trạng thái tunnel

1. Mở **Connections** của `vgw-app-1` → bấm `cn-app1-to-app2` → **Overview**.
2. **Status** phải là **Connected** (có thể mất 1 đến 3 phút, bấm **Refresh**). Làm tương tự với `cn-app2-to-app1`.
3. Xem **Data in / Data out** có số liệu tăng khi bạn gửi traffic.

### 10.2. Kiểm tra route trên VM

VM → **Networking → Network settings** → NIC → **Help → Effective routes**. Phải có route:

| Address prefix | Next hop type |
| --- | --- |
| `192.168.200.0/24` (trên vm-app-1) | **Virtual network gateway** |
| `192.168.100.0/24` (trên vm-app-2) | **Virtual network gateway** |

### 10.3. Kiểm tra chính sách NSG

**Test A: app-1 SSH sang app-2 (phải được).** Từ máy bạn SSH vào `vm-app-1`, rồi:

```bash
ssh azureuser@192.168.200.4
```

Nhập mật khẩu của `vm-app-2`. Vào được là OK. Bạn đang ở trong `vm-app-2`.

**Test B: app-2 gọi HTTPS vào app-1 (phải được).** Trong phiên SSH tới `vm-app-2`:

```bash
curl -k -s -m 10 https://192.168.100.4
curl -k -s -o /dev/null -w "%{http_code}\n" -m 10 https://192.168.100.4
```

Kết quả: `Hello from vm-app-1 over HTTPS` và mã `200`. (`-k` bỏ qua cảnh báo chứng chỉ tự ký.)

**Test C: các luồng phải bị chặn.** Vẫn trong `vm-app-2`:

```bash
curl -s -m 5 http://192.168.100.4 ; echo "exit=$?"
ssh -o ConnectTimeout=5 azureuser@192.168.100.4 ; echo "exit=$?"
ping -c 3 -W 2 192.168.100.4
```

Cả ba phải **timeout** (không có phản hồi, `exit` khác 0, ping mất 100% gói).

Thoát về `vm-app-1` (gõ `exit`), rồi thử chiều ngược lại:

```bash
nc -zv -w 3 192.168.200.4 22      # phải thành công (SSH cho phép)
nc -zv -w 3 192.168.200.4 443     # phải timeout (bị chặn)
ping -c 3 -W 2 192.168.200.4      # phải mất 100% gói (ICMP bị chặn)
```

(Nếu `nc` chưa có, dùng `timeout 3 bash -c '</dev/tcp/192.168.200.4/22' && echo open || echo closed`.)

### 10.4. Bảng kết quả mong đợi

| Test | Từ | Đến | Cổng | Kết quả đúng |
| --- | --- | --- | --- | --- |
| 1 | app-1 | app-2 | 22 | **Thành công** |
| 2 | app-2 | app-1 | 443 | **Thành công** (HTTP 200) |
| 3 | app-2 | app-1 | 80 | Timeout |
| 4 | app-2 | app-1 | 22 | Timeout |
| 5 | app-2 | app-1 | ICMP | Mất gói |
| 6 | app-1 | app-2 | 443 | Timeout |
| 7 | app-1 | app-2 | ICMP | Mất gói |

### 10.5. Công cụ chẩn đoán trên Portal

| Công cụ | Dùng để |
| --- | --- |
| **Network Watcher → IP flow verify** | Chọn VM, hướng, giao thức, IP và cổng. Cho biết **rule NSG nào** cho phép hoặc chặn |
| **VM → Networking → Effective security rules** | Xem danh sách rule thực sự áp dụng cho NIC (gộp NSG subnet và NIC) |
| **Connection → Diagnose and solve problems / VPN troubleshoot** | Kiểm tra tình trạng tunnel |
| **Network Watcher → Next hop** | Kiểm tra gói đến `192.168.x.x` có đi qua gateway không |

---

## 11. Xử lý sự cố

### Tunnel không lên (Status = *Not connected* hoặc *Connecting*)

| Nguyên nhân thường gặp | Cách kiểm tra |
| --- | --- |
| **Shared key khác nhau** giữa 2 connection | Mở từng connection → **Authentication / Shared key**, đặt lại cho giống nhau |
| **LNG nhập sai IP** (đảo IP A và IP B) | `lng-app-2` phải mang **IP B**, `lng-app-1` mang **IP A** |
| **LNG sai Address space** | `lng-app-2` = `192.168.200.0/24`, `lng-app-1` = `192.168.100.0/24` |
| Mới tạo xong connection thứ nhất, **chưa tạo connection thứ hai** | S2S cần **cả hai đầu** cấu hình. Tạo đủ 2 connection |
| Gateway chưa xong (Updating) | Đợi *Provisioning state = Succeeded* |
| Hai address space trùng nhau hoặc chồng với LNG | Kiểm tra lại quy hoạch IP |
| Khác tham số IPsec/IKE hai đầu | Để cả hai **Default**, hoặc đặt cùng policy |

### Tunnel Connected nhưng không ping/SSH được

| Nguyên nhân | Cách xử lý |
| --- | --- |
| NSG chưa mở đúng cổng, sai IP nguồn/đích | **IP flow verify** để biết rule nào chặn |
| IP VM đổi (đang là Dynamic) | Đặt **Static** (bước 4.3), kiểm tra lại IP trong rule |
| Ping không thông | **Đúng thiết kế**: policy không mở ICMP. Test bằng SSH/curl/nc |
| SSH sang app-2 bị từ chối | Kiểm tra user, mật khẩu của `vm-app-2` |
| HTTPS `curl: (7)` / timeout | nginx có nghe 443 không (`sudo ss -tlnp`); NSG in-110 đúng IP |
| Dùng `curl https://192.168.100.4` báo lỗi chứng chỉ | Thêm `-k` (chứng chỉ tự ký) |
| Mở được nhiều hơn mong muốn (ví dụ app-2 ssh được vào app-1) | Quên rule **Deny** (4000 hoặc 4096), rule mặc định `AllowVnetInBound` đang cho phép |

### Không SSH vào `vm-app-1` từ máy bạn

- IP public của bạn đã đổi (nhà mạng cấp IP động): sửa lại rule `Allow-SSH-From-Admin`.
- Chưa gắn `nsg-app-1` vào `snet-app`.
- Quên Public IP (`pip-vm-app-1`), hoặc VM chưa chạy.

---

## 12. Biến thể và mở rộng

- **VNet-to-VNet:** Azure có sẵn loại kết nối **VNet-to-VNet** (không cần LNG, chọn trực tiếp hai gateway), cấu hình ngắn hơn. Bài này dùng **Site-to-site + LNG** để mô phỏng đúng mô hình nối với mạng on-premises thật: chỉ cần đổi LNG thành IP public của router/firewall tại văn phòng.
- **Rẻ hơn:** nếu mục tiêu chỉ là nối hai VNet cùng Azure, **VNet peering** rẻ hơn và nhanh hơn rất nhiều, không cần gateway.
- **Chịu lỗi hơn:** bật **Active-active** (2 gateway instance, 2 Public IP) và BGP, hoặc dùng SKU AZ để chịu lỗi zone.
- **Quản trị VM an toàn hơn:** thay vì mở SSH ra Internet bằng IP của bạn, dùng **Azure Bastion** hoặc **Just-In-Time access**.

---

## 13. Dọn dẹp (rất quan trọng)

1. Portal → **Resource groups → `rg-vpn-lab` → Delete resource group**.
2. Gõ tên nhóm để xác nhận → **Delete**. Việc xoá gateway mất khoảng 10 đến 20 phút.
3. Sau khi xong, kiểm tra **Cost Management** để chắc chắn không còn tài nguyên tính phí (đặc biệt là **VPN Gateway** và **Public IP**).

---

## 14. Tóm tắt nhanh

- S2S VPN cần **2 gateway** (mỗi VNet một cái, trong `GatewaySubnet` /27), **2 Local network gateway** (mô tả site bên kia), **2 Connection** cùng **shared key**.
- LNG mang **Public IP và address space của bên kia**.
- Gateway tốn **30 đến 45 phút** để tạo và **tính tiền theo giờ**, xoá cả resource group khi xong.
- Service tag `VirtualNetwork` **bao gồm cả mạng nối qua VPN**, nên phải thêm rule **Deny** (priority nhỏ hơn 65000) mới thật sự chặn được.
- Chính sách: **app-1 → app-2 chỉ 22**, **app-2 → app-1 chỉ 443**. Mỗi luồng cần Allow ở **cả outbound của bên gửi lẫn inbound của bên nhận**.
- NSG là stateful, chỉ cần mở một chiều khởi tạo. Không gắn NSG vào `GatewaySubnet`.
- Test bằng `ssh`, `curl -k`, `nc`; ICMP bị chặn theo thiết kế.

---

# Azure Application Gateway

> Phần này tổng hợp từ kiến thức về Azure, không lấy từ slide. Giá, giới hạn và tính năng thay đổi theo thời gian (nhiều tính năng còn ở dạng preview), hãy đối chiếu tài liệu chính thức trước khi dùng cho việc thật.

## Tổng quan

- **Application Gateway (AGW)** là dịch vụ cân bằng tải **Layer 7** (HTTP/HTTPS/WebSocket/HTTP2), hoạt động như một **reverse proxy** trong một region.
- Khác Load Balancer (pass-through), AGW **kết thúc kết nối của client**, đọc request (URL, host, header, cookie) rồi **mở kết nối mới** tới backend. Vì vậy IP nguồn mà backend thấy là IP private của AGW (trong `snet-agw`), IP client nằm ở header `X-Forwarded-For`.
- Làm được những việc LB không làm: routing theo URL/host, TLS termination, WAF, cookie affinity, rewrite header/URL, redirect HTTP → HTTPS.
- Là dịch vụ **regional**. Muốn chạy nhiều region thì đặt **Front Door** hoặc **Traffic Manager** phía trước.
- Backend không bắt buộc là VM: có thể là **VMSS, IP/FQDN (cả on-premises qua VPN/ExpressRoute), App Service, VM trong VNet đã peering**.

## SKU

| | Standard_v2 | WAF_v2 | v1 (Standard / WAF) |
| --- | --- | --- | --- |
| Trạng thái | Dùng cho triển khai mới | Dùng cho triển khai mới | **Đã ngừng hỗ trợ (28/04/2026)**, không dùng |
| WAF | Không | **Có** | WAF (CRS 3.0/3.1) |
| Autoscaling | Có (0 đến 125 instance) | Có | Không (cỡ Small/Medium/Large) |
| Zone redundancy | Có | Có | Không |
| Public IP | **Standard, Static** | Standard, Static | Basic, dynamic |
| Rewrite header/URL | Có | Có | Chỉ header (hạn chế) |
| Key Vault certificate | Có | Có | Không |
| mTLS (client cert) | Có | Có | Không |
| Private Link | Có | Có | Không |
| SLA | 99.95% | 99.95% | 99.95% |

> Thực tế chỉ dùng **v2**. Chỉ chọn Standard_v2 khi không cần WAF (rẻ hơn khoảng một nửa phí cố định).

## Các thành phần

```
Client ──► Frontend IP ──► Listener ──► Routing rule ──► Backend settings ──► Backend pool
                              │              │                  ▲
                         (TLS cert)     (path map)        Health probe
                                                        (+ WAF policy gắn ở listener/gateway)
```

### 1. Frontend IP configuration

- **Public**, **Private**, hoặc **cả hai**. Với v2 Public IP phải là **Standard + Static**.
- Có chế độ **chỉ private** (không có public IP), cần bật tính năng riêng và NSG/route kiểm soát chặt hơn. Đây là tính năng mới, đối chiếu tài liệu trước khi dùng.

### 2. Listener

Lắng nghe trên một cặp **frontend IP + port + protocol**.

| Loại | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| **Basic** | Nhận mọi request trên IP/port đó | Một site duy nhất |
| **Multi-site** | Khớp theo **host name** (hỗ trợ wildcard `*.contoso.com`), nhiều site dùng chung một IP/port | `www.contoso.com` và `shop.contoso.com` trên cùng một AGW |

- Protocol: **HTTP** hoặc **HTTPS** (HTTPS cần certificate để TLS termination). Một số bản mới còn có proxy L4 (TLS/TCP), đang là tính năng mới.
- Listener HTTPS hỗ trợ **SNI**, chọn **TLS policy** (nên dùng policy có TLS tối thiểu 1.2) và có thể bật **client certificate (mTLS)**.
- Certificate có thể upload (`.pfx`) hoặc lấy từ **Key Vault** qua **managed identity** (tự cập nhật khi gia hạn).

### 3. Request routing rule

Nối **listener** với **backend**. v2 bắt buộc có **priority** (1 đến 20000, số nhỏ ưu tiên trước).

| Loại rule | Cách hoạt động |
| --- | --- |
| **Basic** | Toàn bộ request của listener đi tới **một** backend pool + backend settings |
| **Path-based** | Dùng **URL path map**: path khác nhau đi tới pool khác nhau, path không khớp đi tới **pool mặc định** |
| **Redirect** | Trả 301/302/307/308 sang listener khác hoặc URL ngoài (ví dụ HTTP → HTTPS) |

Lưu ý về path-based routing:

- Path dùng wildcard `*`, được xét **theo thứ tự**, khớp cái đầu tiên. Nên đặt path cụ thể trước path tổng quát.
- `/images/*` khớp `/images/a.png`. Muốn khớp luôn cả `/images` thì dùng `/images*`.
- Mặc định AGW **giữ nguyên path** khi chuyển tới backend (`/images/a.png` tới backend vẫn là `/images/a.png`). Backend phải có đúng đường dẫn đó, hoặc dùng **URL rewrite** để đổi.
- Path map chỉ xét **path**, không xét host. Muốn tách theo host thì dùng **multi-site listener**. Có thể kết hợp cả hai (nhiều listener, mỗi listener một path map).

### 4. Backend pool

- Danh sách đích: **NIC của VM/VMSS, IP, FQDN, App Service**.
- Backend có thể ở VNet khác (đã peering), on-premises (qua VPN/ExpressRoute), hoặc Internet (FQDN công khai).
- Một AGW có thể có **nhiều pool**, mỗi pool phục vụ một ứng dụng/đường dẫn.

### 5. Backend settings (HTTP settings)

Cách AGW nói chuyện với backend.

| Mục | Ý nghĩa |
| --- | --- |
| **Protocol / Port** | HTTP hoặc HTTPS tới backend. HTTPS = **end-to-end TLS**, cần cấu hình certificate gốc (root CA) tin cậy của backend nếu không phải CA công khai |
| **Cookie-based affinity** | AGW gắn cookie `ApplicationGatewayAffinity`, cùng client luôn về cùng backend |
| **Connection draining** | Khi gỡ backend, cho các kết nối hiện có thời gian hoàn tất (1 đến 3600 giây) |
| **Request time-out** | Chờ phản hồi backend tối đa bao lâu, quá hạn trả **504** (mặc định 20 giây khi tạo bằng Portal) |
| **Override backend path** | Thay path khi gọi backend (ví dụ cắt tiền tố `/api`) |
| **Host name** | Giữ nguyên host header của client, hoặc **override** (ví dụ chọn từ địa chỉ backend, cần thiết cho App Service) |
| **Custom probe** | Chọn health probe tuỳ biến |

### 6. Health probe

AGW kiểm tra từng backend, backend **unhealthy** sẽ không nhận request mới.

- **Probe mặc định:** gửi `GET /` tới cổng và protocol của backend settings, host `127.0.0.1`, interval 30 giây, timeout 30 giây, ngưỡng unhealthy 3. Healthy khi mã trả về **200 đến 399**.
- **Custom probe:** tự chọn host, path (ví dụ `/health`), interval, timeout, ngưỡng, và dải mã chấp nhận (match condition, có thể kiểm tra cả nội dung body).
- Lỗi thường gặp: backend chỉ phục vụ đúng host name nhất định mà probe gửi `127.0.0.1` nên trả 404/redirect, backend bị đánh dấu unhealthy. Khi đó dùng custom probe với đúng host.
- Nếu **mọi** backend của pool đều unhealthy, AGW vẫn thử gửi request tới tất cả (fail-open) thay vì từ chối ngay; người dùng thường thấy **502**.

### 7. Rewrite rule set

Sửa request/response khi đi qua AGW (chỉ v2):

- Thêm, sửa, xoá **header** (ví dụ thêm `Strict-Transport-Security`, bỏ header `Server`).
- **URL rewrite** (path, query string) kèm điều kiện (condition).
- Dùng được biến (server variable) như `client_ip`, `var_host`, `var_uri_path`.

### 8. Custom error page

Trang lỗi tuỳ biến cho **403** và **502** (HTML lưu ở blob/URL công khai).

## Backend pool và Backend settings khác nhau thế nào

Hai thứ này hay bị nhầm vì cùng xuất hiện trong rule và đều thuộc "phía backend". Cách nhớ ngắn gọn:

| | **Backend pool** | **Backend settings** |
| --- | --- | --- |
| Trả lời câu hỏi | **ĐI ĐẾN ĐÂU?** (máy nào nhận request) | **GỌI NHƯ THẾ NÀO?** (giao thức, cổng, cách gọi) |
| Nội dung | Danh sách đích: **VM/NIC, VMSS, IP, FQDN, App Service** | **Protocol** (HTTP/HTTPS), **Port**, cookie affinity, connection draining, timeout, override path/host, **health probe**, trusted root certificate |
| Ví dụ | `pool-images` = {`10.20.1.4`}, `pool-api` = {`10.20.1.5`, `10.20.1.6`} | `bs-http` = HTTP, cổng 80, timeout 20 giây |
| Tên gọi cũ | Backend pool | **HTTP settings** (Portal cũ và CLI vẫn dùng tên này) |
| Lệnh CLI | `az network application-gateway address-pool ...` | `az network application-gateway http-settings ...` |

Ví von: **pool** là danh sách *địa chỉ người nhận*, còn **settings** là *cách gửi* (gửi bằng đường nào, cổng nào, chờ bao lâu, có cần ký nhận bằng HTTPS không).

### Mối quan hệ giữa chúng

```
Listener ──► Routing rule ──┬─► Backend pool      (đến máy nào)
                            └─► Backend settings  (gọi bằng cách nào)
```

- Một **rule** (hoặc một dòng path) luôn chọn **cả hai**: một pool **và** một settings.
- Quan hệ là **nhiều–nhiều**, hai thứ độc lập nhau:
  - **Một settings dùng cho nhiều pool.** Ở Bài 10, `bs-http` dùng chung cho `pool-images` và `pool-api` vì cả hai backend đều nghe HTTP cổng 80.
  - **Một pool dùng với nhiều settings** ở các rule khác nhau (ví dụ cùng một pool nhưng một rule gọi HTTP, rule khác gọi HTTPS).
- **Chia traffic theo pool** (path nào đi VM nào) và **cách nói chuyện với backend** (cổng, TLS, timeout) là hai việc tách riêng, nên được tách thành hai tài nguyên.

### Khi nào tạo thêm pool, khi nào tạo thêm settings

| Tình huống | Tạo thêm |
| --- | --- |
| Có **nhóm máy khác** phục vụ một phần ứng dụng (web, api, images) | **Backend pool** mới |
| Thêm VM cùng vai trò để chia tải | **Không tạo mới**, chỉ thêm VM vào pool hiện có |
| Backend nghe **cổng khác** (ví dụ API ở `8080`) | **Backend settings** mới |
| Backend dùng **HTTPS** (end-to-end TLS) trong khi nhóm khác dùng HTTP | **Backend settings** mới |
| API chậm cần **timeout dài hơn** (ví dụ 120 giây) | **Backend settings** mới |
| Cần **cookie affinity** chỉ cho một ứng dụng | **Backend settings** mới |
| Backend là **App Service** cần đổi host header | **Backend settings** mới (bật override host name) |
| Muốn **probe tuỳ biến** (ví dụ `/health`) cho một nhóm | **Backend settings** mới, gắn custom probe vào đó |

### Điểm dễ nhầm cần nhớ

- **Health probe gắn vào Backend settings, không gắn vào pool.** Vì vậy trạng thái Healthy hoặc Unhealthy trong **Backend health** được tính theo **cặp (pool, settings)**. Cùng một VM, dùng settings khác thì có thể có kết quả khác.
- **Cổng và giao thức nằm ở settings**, không nằm ở pool. Pool chỉ chứa địa chỉ (IP, FQDN, NIC). Vì vậy muốn đổi cổng backend thì sửa settings, không sửa pool.
- **Mọi VM trong cùng pool** nhận cùng một settings khi dùng chung rule (cùng cổng, cùng giao thức), nên các VM trong một pool nên giống nhau.
- Trong **path-based rule**, mỗi dòng path chọn **một pool và một settings riêng**, nên `/api/*` có thể dùng settings timeout dài còn `/images/*` dùng settings mặc định.
- Backend pool **trống** hoặc settings **sai cổng** đều dẫn tới **502**: kiểm tra lần lượt pool có VM chưa, settings có đúng cổng và giao thức chưa.

### Áp dụng cho Bài 10

| Thành phần | Giá trị |
| --- | --- |
| Pool | `pool-images` = VM images, `pool-api` = VM api |
| Settings | `bs-http` = HTTP, 80 (dùng chung cho cả hai pool) |
| Path `/images/*` | `pool-images` + `bs-http` |
| Path `/api/*` | `pool-api` + `bs-http` |
| Mặc định (không khớp path) | `pool-images` + `bs-http` |

Cả hai backend cùng nghe HTTP cổng 80 nên chỉ cần **một** settings. Chỉ khi backend khác cổng, khác giao thức hoặc khác yêu cầu timeout mới cần tạo thêm settings.

## Chi tiết màn hình "Add a routing rule" trên Portal

Màn hình này xuất hiện ở tab **Configuration** khi tạo AGW (hoặc ở **agw → Rules → + Routing rule** sau khi tạo). Một rule gồm: phần chung (tên, priority) và hai tab **Listener** và **Backend targets**. Tên nút và vị trí có thể khác chút tuỳ phiên bản Portal.

```
Add a routing rule
├─ Rule name, Priority
├─ Tab Listener         → client vào bằng cách nào (IP, port, HTTP/HTTPS, host, certificate)
└─ Tab Backend targets  → request đi tới đâu (pool, backend settings, hoặc redirect, path-based)
```

### Phần chung

| Mục | Ý nghĩa | Gợi ý cho Bài 10 |
| --- | --- | --- |
| **Rule name** | Tên rule, phải duy nhất trong gateway | `rule1` |
| **Priority** | Độ ưu tiên từ **1 đến 20000**, số **nhỏ chạy trước**. Bắt buộc với v2. Chỉ quan trọng khi nhiều rule có thể cùng khớp một request (ví dụ nhiều listener trùng port) | `100` |

### Tab 1. Listener

Mô tả "cửa vào" mà client gọi tới.

| Mục | Ý nghĩa | Gợi ý cho Bài 10 |
| --- | --- | --- |
| **Listener name** | Tên listener | `listener-http` |
| **Frontend IP** | Dùng IP nào để nhận traffic: **Public** (`pip-agw`) hay **Private** | Public |
| **Protocol** | **HTTP** hoặc **HTTPS**. HTTPS bắt buộc có certificate (TLS termination) | HTTP |
| **Port** | Cổng lắng nghe | `80` |
| **Listener type** | **Basic**: nhận mọi request vào IP:port này. **Multi site**: chỉ nhận request có đúng host name | Basic |
| **Host type, Host name** (chỉ Multi site) | Host name cần khớp, ví dụ `www.contoso.com`, có thể dùng wildcard `*.contoso.com` | Không cần |
| **Certificate** (chỉ HTTPS) | Upload file `.pfx` kèm mật khẩu, hoặc chọn certificate trong **Key Vault** (cần managed identity) | Không cần |
| **Custom error pages URL** | URL trang HTML riêng cho lỗi 403 hoặc 502 | Để trống |

### Tab 2. Backend targets

Quyết định request đi tới đâu.

**Các ô trong ảnh:**

| Mục | Ý nghĩa | Gợi ý cho Bài 10 |
| --- | --- | --- |
| **Target type** | **Backend pool(s)**: chuyển request tới backend. **Redirection**: trả mã 301/302/303/307/308 để client tự gọi nơi khác | Backend pool(s) |
| **Pool selection algo.** | Cách chọn pool khi chọn Backend pool(s). **Single pool** = mỗi request đi tới **đúng một pool** (đây là cách thường dùng, và là mặc định). Các tuỳ chọn khác (nếu Portal có) dùng để chia traffic giữa nhiều pool | Single pool |
| **Backend pool** | Pool đích của rule. Ở rule path-based, đây là **pool mặc định** cho mọi path không khớp dòng nào bên dưới. Có link **Add new** để tạo pool ngay | `pool-images` |
| **Backend settings** | Cách AGW gọi backend (cổng, giao thức, timeout...). Dùng chung được giữa nhiều pool. Link **Add new** để tạo | `bs-http` |

Nếu **Target type = Redirection** thì các ô sẽ đổi thành:

| Mục | Ý nghĩa |
| --- | --- |
| **Redirection type** | **Permanent (301)**, **Found (302)**, **See other (303)** hoặc **Temporary (307)**. Dùng 301 cho chuyển hướng vĩnh viễn (HTTP → HTTPS) |
| **Redirection target** | **Listener** (chuyển sang một listener khác trong cùng AGW, ví dụ listener HTTPS) hoặc **External site** (URL bên ngoài) |
| **Include query string** | Giữ query string (`?a=1`) khi chuyển hướng |
| **Include path** | Giữ path khi chuyển hướng |

**Add new → Backend settings (tạo `bs-http`):**

| Mục | Ý nghĩa | Gợi ý |
| --- | --- | --- |
| **Name** | Tên cấu hình | `bs-http` |
| **Backend protocol** | HTTP hoặc HTTPS tới backend (HTTPS = end-to-end TLS) | HTTP |
| **Backend port** | Cổng backend lắng nghe | `80` |
| **Cookie-based affinity** | Dính phiên: cùng client luôn về cùng backend nhờ cookie `ApplicationGatewayAffinity` | Disable |
| **Connection draining** | Khi gỡ backend, cho kết nối đang chạy thêm thời gian để hoàn tất | Disable |
| **Request time-out (seconds)** | Chờ backend tối đa bao lâu, quá hạn trả **504** | Mặc định (20) |
| **Override backend path** | Thay đường dẫn khi gọi backend. Ví dụ đặt `/` thì `/images/a.png` tới backend sẽ cắt phần khớp path | Để trống (giữ nguyên path) |
| **Override with new host name** | Đổi host header gửi tới backend (cần cho App Service) | No |
| **Use custom probe** | Dùng health probe tuỳ biến thay vì probe mặc định | No |

### Path-based routing (cuối tab Backend targets)

Phần này biến rule thành **path-based**. Bảng **Path based rules** liệt kê các dòng đã thêm (trong ảnh: `/images/*` → target `images` → `bs-http` → `pool-images`).

Bấm **Add multiple targets to create a path-based rule** để mở màn hình **Add a path**:

| Mục | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| **Target type** | Backend pool(s) hoặc Redirection (giống phía trên) | Backend pool(s) |
| **Path** | Đường dẫn cần khớp, dùng wildcard `*`. **Nhập nhiều path trong một dòng, cách nhau bằng dấu phẩy** (ô gợi ý `/foo/*,/bar/*`) | `/images/*` hoặc `/api/*` |
| **Target name** | Tên dòng path map (khoá nội bộ, phải duy nhất trong rule) | `images`, `api` |
| **Backend settings** | Backend settings dùng cho dòng này (có thể khác nhau cho từng path) | `bs-http` |
| **Backend pool** | Pool nhận request khi path khớp | `pool-images`, `pool-api` |

Nút **Discard changes and go back to routing rules** thoát màn hình thêm path và bỏ thay đổi đang nhập.

**Quy tắc cần nhớ:**

- Bảng này chỉ chứa các path **ngoại lệ**. Request không khớp dòng nào sẽ đi tới **Backend pool + Backend settings ở phía trên** (pool mặc định). Với Bài 10: `/api/*` → `pool-api`, `/images/*` → `pool-images`, mọi thứ còn lại → `pool-images`.
- Path được xét **theo thứ tự trong bảng**, khớp dòng đầu tiên là dừng. Đặt path cụ thể trước path tổng quát.
- Path **không phân biệt hoa thường** và `/images/*` không khớp đúng `/images` (không có dấu `/` cuối). Muốn khớp cả hai dùng `/images*`.
- AGW **giữ nguyên path** khi gọi backend, nên backend phải có `/images/...` và `/api/...` (hoặc dùng Override backend path/URL rewrite).
- Bấm **Add** ở cuối màn hình rule để lưu rule. Rule chưa lưu thì không được tính khi tạo gateway.

**Ánh xạ sang CLI (để đối chiếu):**

| Portal | CLI |
| --- | --- |
| Listener | `az network application-gateway http-listener create` |
| Backend pool | `az network application-gateway address-pool create` |
| Backend settings | `az network application-gateway http-settings create` |
| Dòng trong Path based rules | `az network application-gateway url-path-map rule create` |
| Rule (`rule1`) | `az network application-gateway rule create/update --rule-type PathBasedRouting --url-path-map ...` |

## Mạng và subnet

- AGW phải nằm trong **subnet riêng** (`snet-agw`). Không đặt VM hay tài nguyên khác vào đó (chỉ được đặt thêm AGW khác).
- Kích thước: v2 nên dùng **/24** (đủ cho autoscale tối đa 125 instance). Mỗi instance dùng một IP, thêm IP private frontend nếu có, và Azure giữ 5 IP của subnet.
- **NSG trên `snet-agw`** (nếu gắn) phải cho phép:
  - Inbound **TCP 65200-65535** từ service tag `GatewayManager` (v2). Đây là traffic quản lý, thiếu là gateway lỗi.
  - Inbound từ `AzureLoadBalancer` (health của nền tảng).
  - Inbound **cổng listener** (80/443) từ client (Internet hoặc nguồn bạn muốn).
- **NSG trên subnet backend** phải cho phép traffic từ `snet-agw` tới cổng backend, và cho phép cả health probe (cùng nguồn `snet-agw`).
- **UDR:** v2 yêu cầu đường đi `0.0.0.0/0` ra Internet. Không được trỏ `0.0.0.0/0` sang firewall/NVA trong subnet AGW (trừ chế độ triển khai private nâng cao). Đặt route cụ thể cho dải backend thì được.
- **Peering:** AGW ở hub, backend ở spoke được (cần peering cho phép forwarded traffic khi qua firewall).

## TLS và bảo mật kết nối

| Mô hình | Client ↔ AGW | AGW ↔ Backend | Dùng khi |
| --- | --- | --- | --- |
| **TLS termination (offload)** | HTTPS | HTTP | Giảm tải mã hoá cho backend, quản lý certificate ở một chỗ |
| **End-to-end TLS** | HTTPS | HTTPS | Yêu cầu tuân thủ, dữ liệu nhạy cảm không đi trần trong VNet. AGW giải mã để kiểm tra (WAF, routing) rồi mã hoá lại |
| **TLS passthrough** | Không hỗ trợ ở L7 | | Cần nguyên vẹn TLS tới backend thì dùng Load Balancer |

- **Mutual TLS (mTLS):** AGW yêu cầu client xuất trình certificate, kiểm tra theo CA tin cậy bạn upload.
- **SSL policy:** chọn phiên bản TLS tối thiểu và bộ cipher (predefined hoặc custom). Nên dùng TLS 1.2 trở lên.
- Certificate lấy từ **Key Vault** cần user-assigned **managed identity** có quyền đọc secret.

## Web Application Firewall (WAF_v2)

WAF kiểm tra request ở tầng ứng dụng, chặn các tấn công web phổ biến (SQL injection, XSS, local/remote file inclusion, command injection, bot xấu...).

### WAF policy

- Cấu hình WAF nằm trong **WAF policy** (tài nguyên riêng), có thể gắn ở 3 mức: **toàn gateway**, **theo listener**, **theo path rule**. Mức hẹp hơn ghi đè mức rộng.
- Một policy dùng chung được cho nhiều AGW.

### Mode

| Mode | Hành vi | Dùng khi |
| --- | --- | --- |
| **Detection** | Chỉ **ghi log**, không chặn | Giai đoạn đầu, tinh chỉnh để tránh chặn nhầm |
| **Prevention** | **Chặn** request vi phạm, trả **HTTP 403** | Chạy thật |

> Khi tạo WAF policy từ Portal, mode thường mặc định là **Detection**. Nhớ đổi sang Prevention nếu bài yêu cầu chặn.

### Managed rule set

- **OWASP CRS** (ví dụ 3.2) và **Microsoft Default Rule Set (DRS)**, bản mới dựa trên OWASP và bổ sung rule của Microsoft Threat Intelligence. Nên chọn phiên bản mới nhất được hỗ trợ.
- Thêm **Bot Manager rule set** để chặn bot xấu/cho phép bot tốt.
- Có thể **tắt từng rule** hoặc từng nhóm rule khi gây false positive.

### Anomaly scoring (CRS 3.x trở lên)

- Mỗi rule khớp cộng điểm theo mức độ: **Critical 5, Error 4, Warning 3, Notice 2**.
- Request bị chặn (ở Prevention) khi **tổng điểm ≥ 5**. Vì vậy một rule Critical (như SQLi) chặn ngay, còn vài cảnh báo nhẹ riêng lẻ thì có thể không chặn.

### Custom rule

- Rule do bạn viết, **chạy trước managed rule**, có `priority` (số nhỏ chạy trước).
- Kiểu: **MatchRule** (khớp điều kiện) và **RateLimitRule** (giới hạn số request theo thời gian, theo IP client).
- Điều kiện khớp theo: IP, geo-location, header, query string, URI, body, method...
- Hành động: **Allow, Block, Log** (một số bản có thêm challenge).

### Exclusion

Loại một trường (header, cookie, tham số) khỏi việc kiểm tra để tránh false positive (ví dụ trường chứa HTML hợp lệ).

### Giới hạn cần biết

- Có giới hạn kích thước body được kiểm tra và kích thước upload; bật/tắt **request body inspection** được.
- WAF **không thay** cho bảo mật ứng dụng (xác thực, phân quyền, code an toàn). Nó là lớp phòng thủ bổ sung.
- Nên kết hợp **DDoS Protection** cho Public IP khi cần chống tấn công volumetric (WAF chủ yếu xử lý L7).

## WAF policy chi tiết (Application Gateway WAF policy)

> Phần này đi sâu hơn mục "Web Application Firewall (WAF_v2)" ở trên. Tên mục và tuỳ chọn có thể khác chút tuỳ phiên bản Portal; rule set và giới hạn thay đổi theo thời gian, đối chiếu tài liệu chính thức khi dùng thật.

### 1. WAF policy là gì

- **WAF policy** (`Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies`) là một **tài nguyên riêng**, chứa toàn bộ cấu hình WAF, sau đó **gắn (associate)** vào Application Gateway.
- Chỉ dùng được với SKU **WAF_v2**. Gateway Standard_v2 không gắn được policy.
- Thay thế cách cũ là **WAF configuration** nhúng thẳng trong gateway (legacy). Policy mới có nhiều tính năng hơn (custom rule nâng cao, rate limit, geo-match, bot protection, gắn theo từng site/path, rule set mới) nên nên dùng policy, và có thể **migrate** cấu hình cũ sang policy.
- Một policy có thể dùng chung cho **nhiều gateway/listener**, và nên tạo cùng region với gateway cho đơn giản.

```
WAF policy
├─ Policy settings      (state, mode, giới hạn body, custom response, JS challenge)
├─ Managed rules        (rule set OWASP/DRS/Bot + exclusion + override từng rule)
├─ Custom rules         (rule tự viết, chạy TRƯỚC managed rules)
├─ Sensitive data       (log scrubbing: che dữ liệu nhạy cảm trong log)
└─ Associations         (gắn vào: gateway / listener / path rule)
```

### 2. Các trang trong Portal (`waf-agw`)

| Trang | Dùng để |
| --- | --- |
| **Overview** | Xem **Policy state**, **Policy mode**, số **Associations**. Có nút **Switch to prevention mode** (hoặc **Switch to detection mode**), **Disable**, **Delete**, **Refresh** |
| **Policy settings** | Giới hạn body, custom response, JS challenge (**không** có ô Mode ở đây, Mode nằm ở Overview) |
| **Managed rules** | Gán rule set, tắt/bật từng rule, đổi action từng rule, tạo exclusion |
| **Custom rules** | Thêm rule tự viết (`+ Add custom rule`) |
| **Associations** | Gắn policy vào gateway, listener, path rule |
| **Sensitive data** | Log scrubbing |
| **Properties, Locks, Activity log, Access control (IAM)** | Thuộc tính, khoá xoá, lịch sử thao tác, phân quyền |

### 3. Policy state và Policy mode

| | Giá trị | Ý nghĩa |
| --- | --- | --- |
| **Policy state** | Enabled / Disabled | **Disabled** = policy tồn tại nhưng **không kiểm tra gì cả** |
| **Policy mode** | **Detection** | Phát hiện và **chỉ ghi log**, request vẫn đi qua tới backend |
| | **Prevention** | Request vi phạm bị **chặn**, client nhận **HTTP 403** (hoặc mã bạn tự đặt) |

- Policy tạo bằng Portal thường mặc định **Detection**. Muốn chặn phải **chuyển sang Prevention**.
- Cấu hình mới cần **vài phút** mới áp dụng hết lên các instance của gateway.
- Quy trình triển khai thực tế: **Detection** → đọc log, xử lý false positive → **Prevention**.

### 4. Policy settings (từng ô)

| Mục | Ý nghĩa | Ghi chú |
| --- | --- | --- |
| **Enforce request body inspection** | Có kiểm tra **nội dung body** của request (POST/PUT, JSON, form) hay không | Tắt thì WAF chỉ xem URL, header, cookie, **bỏ qua body**, dễ lọt tấn công qua body |
| **Maximum request body inspection limit (KB)** | Phần body **đầu tiên** được WAF đọc để kiểm tra (mặc định 128) | Phần vượt quá giới hạn **không được kiểm tra** |
| **Enforce custom maximum request body limit** + **Maximum request body size (KB)** | Giới hạn kích thước body tối đa; vượt thì bị từ chối (thường 413) | Không kể file upload |
| **Enforce maximum file upload limit** + **Maximum file upload size (MB)** | Giới hạn dung lượng file upload (mặc định 100 MB) | Giới hạn trần phụ thuộc rule set, đối chiếu tài liệu |
| **Block response status code** | Mã trả về khi chặn, mặc định **403** | Chỉ chấp nhận một số mã cố định (ví dụ 403, 405, 406, 429) |
| **Block response body** | Nội dung HTML trả về khi chặn | Qua API/CLI cần mã hoá **base64** |
| **JavaScript Challenge expiration (mins)** | Thời gian cookie thử thách JS còn hiệu lực (mặc định 30) | Dùng khi rule có action **JS Challenge** (phân biệt người và bot) |

> WAF chỉ kiểm tra **request đi vào**. Nó **không** kiểm tra response từ backend và không kiểm tra nội dung frame WebSocket.

### 5. Managed rules

#### Rule set (bộ rule do Microsoft duy trì)

| Rule set | Ghi chú |
| --- | --- |
| **OWASP CRS 3.2** | Bộ rule OWASP Core Rule Set phổ biến, đang được hỗ trợ. CRS 3.0 và 3.1 là bản cũ, nên tránh |
| **Microsoft Default Rule Set (DRS) 2.x** | Bản mới của Microsoft, dựa trên OWASP, thêm rule từ Microsoft Threat Intelligence, ít false positive hơn. **Nên chọn bản mới nhất** nếu bài không yêu cầu đúng OWASP |
| **Bot Manager rule set** | Phân loại bot: bot xấu (scraper, scanner), bot tốt (search engine), bot chưa xác định. Chạy kèm rule set chính |

#### Rule group (nhóm theo loại tấn công)

Mỗi rule set chia thành các nhóm, ví dụ: `REQUEST-942-APPLICATION-ATTACK-SQLI` (SQL injection), `REQUEST-941-...-XSS` (XSS), `...-LFI`, `...-RFI`, `...-RCE` (thực thi lệnh), `...-PHP`, `...-JAVA`, `PROTOCOL-ENFORCEMENT`, `PROTOCOL-ATTACK`, `METHOD-ENFORCEMENT`, `GENERAL`, `MS-ThreatIntel-*`. Mỗi rule có **Rule ID** (ví dụ `942100`: SQLi phát hiện bằng libinjection).

Rule hay gặp khi làm lab:

| Rule ID | Ý nghĩa |
| --- | --- |
| **942100, 942130...** | SQL injection (ví dụ `' OR '1'='1`) |
| **941100...** | XSS |
| **920350** | Host header là địa chỉ IP (xuất hiện khi gọi thẳng `http://<IP>/`, thường chỉ cộng ít điểm) |
| **949110** | **Inbound Anomaly Score Exceeded**: tổng điểm vượt ngưỡng, đây là rule thực sự **chặn** request ở chế độ anomaly scoring |

#### Anomaly scoring (CRS 3.x và DRS 2.x)

- Mỗi rule khớp **cộng điểm** theo mức: **Critical = 5, Error = 4, Warning = 3, Notice = 2**.
- Cuối request, nếu **tổng điểm ≥ 5** thì rule 949110 kích hoạt: ở **Prevention** request bị chặn, ở **Detection** chỉ ghi log.
- Hệ quả: một rule Critical (SQLi) chặn ngay; vài rule Warning riêng lẻ (3 điểm) thì **chưa chặn**, nhưng hai rule Warning cộng lại (6) thì chặn.

#### Tuỳ chỉnh rule

| Thao tác | Ý nghĩa |
| --- | --- |
| **Enable / Disable rule** (hoặc cả rule group) | Tắt rule gây **false positive**. Tắt càng ít càng tốt |
| **Change action** (một số rule set) | Đổi action của một rule: **Log**, **Block**, **AnomalyScoring**, **JS Challenge** |
| **Exclusion** | Loại **một trường cụ thể** khỏi việc kiểm tra thay vì tắt cả rule (xem dưới) |

#### Exclusion (ngoại lệ)

Dùng khi một trường hợp lệ bị chặn nhầm (ví dụ ô nhập HTML, token chứa ký tự lạ). Cấu hình gồm:

| Mục | Giá trị |
| --- | --- |
| **Match variable** | Request header name, Request cookie name, Request args name (query string), Request body POST args name, Request body JSON args name |
| **Selector match operator** | Equals, Starts with, Ends with, Contains, Equals any |
| **Selector** | Tên trường, ví dụ `comment` hoặc `X-Custom` |
| **Áp dụng cho** | Toàn bộ rule set, một rule group, hoặc từng rule cụ thể |

> Ưu tiên **exclusion hẹp** (đúng trường, đúng rule) hơn là tắt rule, vì tắt rule làm mất bảo vệ cho mọi request.

### 6. Custom rules

Rule do bạn tự viết, **chạy trước managed rules**.

| Mục | Ý nghĩa |
| --- | --- |
| **Priority** | **1 đến 100**, **số nhỏ chạy trước**, không được trùng |
| **Rule type** | **MatchRule** (khớp điều kiện) hoặc **RateLimitRule** (giới hạn số request) |
| **Match conditions** | Một hoặc nhiều điều kiện. **Nhiều condition trong một rule là AND**; nhiều **giá trị** trong một condition là OR |
| **Match variable** | `RemoteAddr` (IP client), `RequestMethod`, `QueryString`, `PostArgs`, `RequestUri`, `RequestHeaders`, `RequestBody`, `RequestCookies`, `SocketAddr` |
| **Operator** | `IPMatch`, `Equal`, `Contains`, `BeginsWith`, `EndsWith`, `LessThan`/`GreaterThan` (và `OrEqual`), `Regex`, `GeoMatch` |
| **Negate** | Đảo điều kiện (ví dụ "IP **không** thuộc dải này") |
| **Transform** | Chuẩn hoá giá trị trước khi so khớp: `Lowercase`, `Trim`, `UrlDecode`, `UrlEncode`, `RemoveNulls`, `HtmlEntityDecode` |
| **Action** | **Allow** (cho qua, **bỏ qua** các rule còn lại), **Block** (chặn), **Log** (ghi log, tiếp tục xét rule sau), **JS Challenge** |

**Rate limit rule** có thêm: **Duration** (1 hoặc 5 phút), **Threshold** (số request tối đa trong khoảng đó) và **Group by** (theo `ClientAddr` hoặc `GeoLocation`, hoặc không gom). Dùng để chặn brute-force đăng nhập, scraper.

**Thứ tự xử lý một request:**

```
Custom rules (theo priority)  →  Bot Manager  →  Managed rule set (CRS/DRS)  →  Backend
   Allow: qua luôn, bỏ qua phần sau        Block: dừng ngay, trả 403
```

Ví dụ thực tế:

- Chặn theo quốc gia: `RemoteAddr` + `GeoMatch` = `CN` → Block.
- Chỉ cho văn phòng vào trang admin: điều kiện 1 `RequestUri` Contains `/admin`, điều kiện 2 `RemoteAddr` **Negate** `IPMatch` dải IP văn phòng → Block.
- Cho phép IP monitoring bỏ qua WAF: `IPMatch` → **Allow** (priority nhỏ nhất).

### 7. Associations (gắn policy)

| Mức gắn | Phạm vi | Dùng khi |
| --- | --- | --- |
| **Gateway (global)** | Mọi listener của gateway | Policy mặc định |
| **Listener (per-site)** | Chỉ một listener (một site/host) | Mỗi site một mức bảo vệ khác nhau |
| **Path rule (per-URI)** | Chỉ một path trong path-based rule | `/api/*` cần luật chặt hơn `/images/*` |

- **Mức hẹp hơn ghi đè hoàn toàn** mức rộng hơn (không gộp rule của hai policy). Listener có policy riêng thì policy của gateway **không áp dụng** cho listener đó.
- Policy **chưa gắn** vào đâu thì không có tác dụng (Overview hiện `Associations: 0`).
- Một policy gắn được nhiều gateway/listener; một listener chỉ có **một** policy.

### 8. Sensitive data (log scrubbing)

Che giá trị nhạy cảm trong log WAF (hiện thành `********`) để mật khẩu, token không lộ trong Log Analytics.

- Chọn **Match variable**: Request Header Names, Request Cookie Names, Request Args Names, Request Post Args Names, Request JSON Args Names, Request IP Address.
- Chọn **operator**: `Equals` (đúng tên) hoặc `Equals Any` (mọi giá trị của loại đó) và **selector** (ví dụ `password`).

### 9. Giám sát và log của WAF

1. Bật **Diagnostic settings** của **gateway** (không phải của policy), chọn log **ApplicationGatewayFirewallLog**, gửi vào **Log Analytics workspace**.
2. Trường quan trọng: `ruleId`, `ruleGroup`, `message`, **`action`** (`Matched`, `Detected`, `Blocked`, `Allowed`), `clientIp`, `requestUri`, `hostname`, `policyId`, `policyScope` (Global, Listener, Location), `transactionId`.
3. **Metric** liên quan: **WAF Total Requests**, **WAF Managed Rule Matches**, **WAF Custom Rule Matches**, **WAF Bot Protection Matches**.

Truy vấn KQL xem request bị WAF xử lý:

```kusto
AzureDiagnostics
| where ResourceType == "APPLICATIONGATEWAYS" and Category == "ApplicationGatewayFirewallLog"
| project TimeGenerated, clientIp_s, requestUri_s, ruleId_s, action_s, Message
| order by TimeGenerated desc
```

Gom theo rule để tìm rule gây false positive nhiều nhất:

```kusto
AzureDiagnostics
| where Category == "ApplicationGatewayFirewallLog"
| summarize hits = count() by ruleId_s, Message
| order by hits desc
```

### 10. Quy trình tinh chỉnh (tuning) khuyến nghị

1. Tạo policy, gán rule set mới nhất, để **Detection**, gắn vào gateway.
2. Chạy traffic thật hoặc test kỹ (đủ các chức năng ứng dụng) trong vài ngày.
3. Đọc **Firewall log**, tìm rule khớp với request **hợp lệ** (false positive).
4. Xử lý từng cái: ưu tiên **exclusion hẹp**, sau đó mới **tắt rule**, cuối cùng mới giảm mức bảo vệ.
5. Thêm **custom rule** (rate limit, geo, allow-list IP quản trị).
6. Chuyển sang **Prevention**, theo dõi log thêm một thời gian.

### 11. Tạo và cấu hình bằng Azure CLI

```bash
# Tạo policy với OWASP 3.2, rồi chuyển Prevention
az network application-gateway waf-policy create -g $RG -n waf-agw --type OWASP --version 3.2
az network application-gateway waf-policy policy-setting update -g $RG --policy-name waf-agw \
  --state Enabled --mode Prevention

# Xem trạng thái nhanh
az network application-gateway waf-policy show -g $RG -n waf-agw \
  --query "{mode:policySettings.mode, state:policySettings.state, rulesets:managedRules.managedRuleSets[].{t:ruleSetType,v:ruleSetVersion}, gateways:applicationGateways[].id}" -o jsonc

# Tắt một rule gây false positive
az network application-gateway waf-policy managed-rule rule-set add -g $RG --policy-name waf-agw \
  --type OWASP --version 3.2 \
  --group-name REQUEST-942-APPLICATION-ATTACK-SQLI --rules 942100

# Exclusion: bỏ qua trường query string tên "comment"
az network application-gateway waf-policy managed-rule exclusion add -g $RG --policy-name waf-agw \
  --match-variable RequestArgNames --selector-match-operator Equals --selector comment

# Gắn policy vào gateway
az network application-gateway update -g $RG -n agw-lab --waf-policy waf-agw
```

> Lệnh `rule-set add ... --rules` ở trên **tắt** các rule được liệt kê trong nhóm đó. Cú pháp CLI thay đổi theo phiên bản, dùng `--help` để đối chiếu.

### 12. Xử lý sự cố WAF

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
| --- | --- | --- |
| **Tấn công thử không bị chặn** (ví dụ `?id=1' OR '1'='1` vẫn ra nội dung) | Mode còn **Detection**; policy **chưa gắn** (Associations = 0); rule set **trống hoặc bị disable**; Policy state **Disabled**; listener/path có **policy riêng** ghi đè; **chưa đợi** cấu hình áp dụng | Kiểm tra lần lượt Overview (mode, state), Managed rules, Associations; đợi 1 đến 5 phút; test bằng `curl` thay vì trình duyệt |
| **Request hợp lệ bị 403** | False positive của một rule | Xem Firewall log lấy `ruleId`, tạo exclusion hẹp hoặc tắt rule đó |
| **Chỉ thấy log `Detected`, không `Blocked`** | Đang ở Detection | Chuyển Prevention |
| **POST có body độc hại vẫn qua** | Tắt body inspection, hoặc payload nằm sau 128 KB đầu | Bật **Enforce request body inspection**, xem giới hạn |
| **413** | Body hoặc file upload vượt giới hạn trong Policy settings | Tăng giới hạn hợp lý hoặc đổi cách upload |
| Không thấy log | Chưa bật **Diagnostic settings** cho **gateway** | Bật log `ApplicationGatewayFirewallLog` |

Phân biệt **403 do WAF** và **403 do backend**: trang chặn của WAF là trang `403 Forbidden` kèm chữ `Microsoft-Azure-Application-Gateway/v2`; còn 403 từ nginx có chữ `nginx`. Cách chắc chắn nhất là tìm `transactionId` hoặc `ruleId` trong Firewall log.

### 13. Điểm cần nhớ về WAF policy

- WAF policy là **tài nguyên riêng**, phải **gắn** vào gateway/listener/path thì mới có tác dụng.
- **Mode** nằm ở **Overview**, không phải Policy settings. Mặc định thường là **Detection**, muốn chặn phải đổi sang **Prevention**.
- Thứ tự: **Custom rules → Bot Manager → Managed rules**. `Allow` ở custom rule bỏ qua phần còn lại.
- CRS 3.x và DRS 2.x dùng **anomaly scoring**, ngưỡng chặn là **5**.
- Policy mức **hẹp hơn ghi đè hoàn toàn** mức rộng hơn.
- WAF chỉ kiểm tra **request vào**, giới hạn kiểm tra body **128 KB đầu**.
- Triển khai theo vòng: **Detection → tinh chỉnh → Prevention**.

## Autoscaling, tính sẵn sàng và hiệu năng

- v2 **autoscale**: đặt **min** và **max** instance (min có thể 0, max tối đa 125), hoặc chọn **manual** số instance cố định.
- **Capacity Unit (CU)** là đơn vị tính phí theo mức dùng. Mỗi CU đo theo mức lớn nhất của ba thứ: tính toán (compute unit), kết nối bền (khoảng 2500 persistent connection) và băng thông (khoảng 2.22 Mbps).
- Với tải ổn định/cần phản ứng nhanh, nên đặt **min instance > 0** vì scale-out mất vài phút.
- **Availability Zones:** chọn nhiều zone để zone-redundant, SLA 99.95%.
- Hỗ trợ **HTTP/2** (phía client), **WebSocket**, **connection draining**.

## Tích hợp

- **AKS:** *Application Gateway Ingress Controller (AGIC)* dùng AGW làm ingress. Hướng mới hơn là *Application Gateway for Containers*.
- **Key Vault:** lấy certificate, tự động cập nhật.
- **Private Link:** cho phép truy cập AGW qua private endpoint.
- **Azure Monitor / Log Analytics / Microsoft Sentinel:** thu log và metric.
- **Front Door → AGW:** Front Door lo CDN/global, AGW lo L7 trong region. Có thể khoá AGW chỉ nhận traffic từ Front Door (service tag `AzureFrontDoor.Backend` + kiểm tra header `X-Azure-FDID`).

## Giám sát và xử lý sự cố

### Metric chính

| Metric | Ý nghĩa |
| --- | --- |
| Healthy / Unhealthy host count | Số backend khoẻ và hỏng (theo pool/settings) |
| Total requests, Failed requests | Lưu lượng và số request lỗi |
| Response status | Số response theo mã (2xx, 4xx, 5xx) |
| Backend response status | Mã do **backend** trả về (phân biệt lỗi từ AGW và từ backend) |
| Backend first byte response time | Độ trễ backend |
| Compute Unit, Capacity Unit | Mức tiêu thụ, dùng để quyết định min/max autoscale và ước tính chi phí |
| Current connections, Throughput | Kết nối và băng thông |

### Log (Diagnostic settings)

- **ApplicationGatewayAccessLog:** từng request (client IP, URL, mã trả về, backend nào).
- **ApplicationGatewayFirewallLog:** request bị WAF khớp rule (rule ID, mode, action). Dùng để biết chặn nhầm rule nào.
- **ApplicationGatewayPerformanceLog:** chỉ v1.
- Bật **Backend health** trong Portal (hoặc `az network application-gateway show-backend-health`) để xem từng backend healthy hay unhealthy và lý do.

### Mã lỗi hay gặp

| Mã | Nguyên nhân thường gặp |
| --- | --- |
| **502 Bad Gateway** | Backend unhealthy/không phản hồi; NSG backend chặn `snet-agw`; probe sai host/path; certificate backend không khớp (end-to-end TLS); backend đóng kết nối |
| **504 Gateway Timeout** | Backend trả lời chậm hơn **request time-out** của backend settings |
| **403 Forbidden** | **WAF chặn** (Prevention), hoặc custom rule Block; xem Firewall log |
| **400 Bad Request** | Header/request không hợp lệ, hoặc kích thước vượt giới hạn |
| **404** | Không có path/host khớp và pool mặc định không có nội dung đó |
| Gateway lỗi hoặc `Failed` | Thiếu rule NSG `GatewayManager` 65200-65535, subnet quá nhỏ, hoặc UDR sai |

Mẹo debug khi redirect lạ: app backend tự redirect sang hostname nội bộ của nó. Giữ host header gốc của client (không override) hoặc cấu hình app dùng `X-Forwarded-Host`.

## Chi phí (tham khảo, đối chiếu trang giá của Azure)

- Tính theo giờ gồm **phí cố định** (theo gateway) và **phí Capacity Unit** theo mức dùng thực tế. Thêm Public IP và băng thông ra ngoài.
- Theo ước tính trong `bai-tap-network.md`: WAF_v2 khoảng **$0.443/giờ cố định + khoảng $0.0144/CU/giờ**, tức khoảng **$330/tháng** nếu để chạy liên tục. Standard_v2 rẻ hơn khoảng một nửa phí cố định.
- **Stop/Start:** gateway v2 dừng được bằng `az network application-gateway stop` và **không bị tính tiền khi đang stopped**. Dừng thay vì xoá nếu muốn giữ cấu hình.

## So sánh với các dịch vụ khác

| | Load Balancer | **Application Gateway** | Front Door | Traffic Manager |
| --- | --- | --- | --- | --- |
| Tầng | L4 | **L7 (HTTP/S)** | L7 | DNS |
| Phạm vi | Regional (hoặc global tier) | **Regional** | Toàn cầu (edge) | Toàn cầu |
| Giao thức | TCP/UDP bất kỳ | **HTTP/HTTPS/WebSocket** | HTTP/HTTPS | Mọi thứ có tên DNS |
| Routing theo URL/host | Không | **Có** | Có | Không (theo DNS) |
| TLS termination | Không | **Có** | Có | Không |
| WAF | Không | **Có** (WAF_v2) | Có (Premium/Standard) | Không |
| Traffic đi qua dịch vụ | Có | **Có** | Có | Không (chỉ trả lời DNS) |
| Backend private (VNet) | Có | **Có** | Qua Private Link (Premium) | Không |

**Chọn nhanh:**

- Web/API trong **một region**, cần URL routing hoặc WAF hoặc TLS termination → **Application Gateway**.
- Traffic **không phải HTTP** (SQL, RDP, game, MQTT) hoặc cần tốc độ tối đa → **Load Balancer**.
- Ứng dụng **nhiều region**, cần CDN, failover toàn cầu → **Front Door** (có thể đặt trước AGW).
- Chỉ cần failover theo DNS cho nhiều loại dịch vụ → **Traffic Manager**.
- Mẫu kết hợp phổ biến: **Front Door → Application Gateway (WAF) → Load Balancer (internal) → VM**.

## Hạn chế cần nhớ

- Chỉ hỗ trợ **HTTP/HTTPS/WebSocket** (và L4 proxy ở bản mới), không phải mọi TCP/UDP.
- Chỉ trong **một region**; backend ở region khác vẫn đi được qua peering nhưng tăng độ trễ.
- Subnet **riêng**, nên đặt kích thước **/24**; không đổi subnet sau khi tạo dễ dàng.
- Khi đổi cấu hình lớn (ví dụ SKU, subnet), có thể phải **tạo lại**.
- Thời gian tạo/cập nhật gateway **vài phút đến hơn chục phút**; trong lúc `Updating` không sửa thêm được.
- Có **giới hạn** số listener, rule, pool, certificate và kích thước request/header (đối chiếu trang *Azure subscription and service limits*).
- Backend chỉ thấy **IP của AGW** làm nguồn; muốn IP thật của client phải đọc `X-Forwarded-For`.

## Lab: Application Gateway WAF với path-based routing

Mô hình đã làm ở Bài 10 trong `bai-tap-network.md`.

```
Internet → pip-agw → AGW WAF_v2 (snet-agw 10.20.0.0/24)
                        ├─ /images/* → pool-images → vm-images (snet-web 10.20.1.0/24)
                        ├─ /api/*    → pool-api    → vm-api
                        └─ còn lại   → pool mặc định
```

Các bước chính (Portal hoặc CLI):

1. Tạo VNet `10.20.0.0/16` với `snet-agw` (`/24`) và `snet-web` (`/24`).
2. Tạo 2 VM nginx trong `snet-web` (cloud-init tạo sẵn `/images/index.html` và `/api/index.html`, in ra `hostname`). Mở NSG chỉ cho phép từ `snet-agw`, không mở SSH ra Internet.
3. Tạo WAF policy: OWASP, **Prevention**.
4. Tạo AGW `WAF_v2` (capacity 1), frontend Public IP, listener HTTP 80, backend settings HTTP 80.
5. Thêm 2 pool, URL path map (`/images/*` → `pool-images`, `/api/*` → `pool-api`), rule `PathBasedRouting`.
6. Kiểm tra:

```bash
curl http://$PIP/images/        # images - vm-images
curl http://$PIP/api/           # api - vm-api
curl -i -G --data-urlencode "id=1' OR '1'='1" http://$PIP/    # HTTP 403 (WAF chặn)
```

7. Nếu 502: xem **Backend health**. Nếu 403 ngoài ý muốn: xem **Firewall log** để biết rule nào chặn.

Custom rule mẫu (chặn User-Agent chứa `sqlmap`):

```bash
az network application-gateway waf-policy custom-rule create -g $RG --policy-name waf-agw \
  -n blocksqlmap --priority 10 --rule-type MatchRule --action Block
az network application-gateway waf-policy custom-rule match-condition add -g $RG --policy-name waf-agw \
  -n blocksqlmap --match-variables RequestHeaders.User-Agent --operator Contains \
  --values sqlmap --transform Lowercase
```

Dừng và chạy lại để tiết kiệm tiền:

```bash
az network application-gateway stop  -g $RG -n agw-lab
az network application-gateway start -g $RG -n agw-lab
```

**Dọn dẹp:** xoá cả resource group (`az group delete -n rg-agw --yes --no-wait`), vì AGW tính tiền theo giờ.

## Tóm tắt nhanh

- AGW = **reverse proxy L7** trong một region: kết thúc kết nối client, đọc HTTP, rồi gọi backend.
- Chuỗi cấu hình: **Frontend IP → Listener → Routing rule → Backend settings → Backend pool**, kèm **Health probe**.
- **Path-based** (`/images/*`, `/api/*`) dùng URL path map; **Multi-site** dùng host name. Path giữ nguyên khi tới backend trừ khi rewrite.
- **Subnet riêng /24**; NSG phải cho phép **`GatewayManager` TCP 65200-65535**; không trỏ `0.0.0.0/0` sang NVA.
- **WAF_v2:** policy có mode **Detection** (chỉ log) và **Prevention** (chặn, trả **403**); rule set OWASP/DRS dùng **anomaly scoring** (ngưỡng 5); thêm **custom rule** và **exclusion**.
- **502** thường do backend unhealthy hoặc NSG/probe sai; **504** do timeout; **403** do WAF.
- Chọn **AGW** cho web L7 một region; **LB** cho TCP/UDP; **Front Door** cho đa region. Không dùng v1 (đã ngừng hỗ trợ).
- Đắt (khoảng **$330/tháng**): chạy xong thì **xoá hoặc stop**.

---

# Azure Route Table (User Defined Route - UDR)

> Phần này tổng hợp từ kiến thức về Azure, không lấy từ slide. Giá, giới hạn và tên tuỳ chọn thay đổi theo thời gian, hãy đối chiếu tài liệu chính thức. Các lệnh trong bài tập **chưa được chạy thử**, nếu lệnh nào lỗi hãy kiểm tra lại cú pháp bằng `--help`.

## Tổng quan

- Mỗi gói tin ra khỏi một VM đều được Azure tra **bảng định tuyến (route table)** của subnet để biết gửi tiếp đến đâu (**next hop**).
- Azure tự tạo sẵn **system route**, bạn không cần cấu hình gì thì VM vẫn nói chuyện được với VM khác trong VNet và ra Internet.
- Khi muốn **thay đổi đường đi** (ví dụ ép mọi traffic qua firewall), bạn tạo **Route table** chứa các **User Defined Route (UDR)** rồi **gắn vào subnet**.
- Route table chỉ là **chỉ đường**, không phải bộ lọc. Chặn hoặc cho phép traffic là việc của **NSG** hoặc firewall.

> Ví von: system route là **bản đồ mặc định** của thành phố. UDR là **biển chỉ đường tạm** bạn dựng thêm ("xe đi hướng kia thì rẽ phải vào bãi kiểm tra"). Biển cụ thể hơn thì tài xế nghe theo biển đó.

## System route (route mặc định của Azure)

| Địa chỉ đích | Next hop | Ý nghĩa |
| --- | --- | --- |
| Address space của VNet (ví dụ `10.30.0.0/16`) | **Virtual network** | Đi thẳng tới VM khác trong VNet |
| `0.0.0.0/0` | **Internet** | Mọi thứ không khớp route khác thì ra Internet |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10` | **None** | Dải private/CGNAT **không thuộc VNet** thì bị bỏ (drop), trừ khi có route cụ thể hơn |

Azure **tự thêm route** khi bạn bật một số tính năng:

| Tính năng | Route được thêm |
| --- | --- |
| **VNet peering** | Address space của VNet bên kia, next hop **VNet peering** |
| **VPN/ExpressRoute gateway** (có BGP hoặc Local network gateway) | Prefix on-premises, next hop **Virtual network gateway** |
| **Service endpoint** | Prefix của dịch vụ, next hop **VirtualNetworkServiceEndpoint** |
| **Azure Route Server** | Prefix học được từ NVA qua BGP (xem phần Route Server) |

## Các loại next hop của UDR

| Next hop type | Ý nghĩa | Dùng khi |
| --- | --- | --- |
| **Virtual appliance** | Gửi tới một **địa chỉ IP private** (NVA hoặc Azure Firewall) | Ép traffic qua firewall/router |
| **Virtual network gateway** | Gửi vào VPN/ExpressRoute gateway | Đưa một dải cụ thể sang on-premises |
| **Virtual network** | Giữ đường đi nội bộ VNet | Tạo **ngoại lệ** cho dải con khi route rộng hơn trỏ đi chỗ khác |
| **Internet** | Ra Internet trực tiếp | Cho một dải cụ thể ra thẳng Internet (bỏ qua firewall) |
| **None** | **Bỏ gói tin** (blackhole) | Chặn hoàn toàn một dải đích |

## Cách Azure chọn route (rất quan trọng)

Với mỗi gói tin, Azure làm theo thứ tự:

1. **Longest prefix match:** chọn route có **prefix dài nhất** khớp với IP đích (`/24` thắng `/16`, `/32` thắng tất cả).
2. Nếu **cùng độ dài prefix**, ưu tiên: **UDR > BGP > System route**.

```
Đích 10.30.3.4, các route khả dụng:
  0.0.0.0/0       → Internet            (/0,  ngắn nhất)
  10.30.0.0/16    → Virtual network     (/16, system)
  10.30.3.0/24    → Virtual appliance   (/24, UDR)    ← THẮNG (dài nhất)
```

> Tạo UDR **trùng prefix** với system route (ví dụ `0.0.0.0/0`) thì UDR **thay thế** route mặc định, và route mặc định đó hiện trạng thái **Invalid** trong Effective routes.

## Thành phần và cách gắn

- **Route table** là tài nguyên riêng, chứa nhiều route. Mỗi route gồm: **Name**, **Address prefix** (CIDR hoặc service tag), **Next hop type**, **Next hop IP** (nếu là Virtual appliance).
- **Gắn vào subnet**, không gắn vào VNet hay NIC. Một subnet chỉ có **một** route table; một route table gắn được **nhiều** subnet.
- Route table phải cùng **region** và **subscription** với VNet chứa subnet.
- **Propagate gateway routes** (CLI: `--disable-bgp-route-propagation`):
  - **Yes** (mặc định): route học qua BGP từ VPN/ExpressRoute/Route Server **vẫn được thêm** vào subnet.
  - **No**: các route BGP **bị chặn**, subnet chỉ dùng system route và UDR. Dùng khi muốn đảm bảo UDR (ví dụ `0.0.0.0/0` → firewall) không bị route BGP ghi đè.
- Address prefix có thể là **service tag** (ví dụ `Storage`, `Sql`), tiện cho việc cho một dịch vụ Azure đi thẳng Internet hoặc qua firewall.
- Giới hạn tham khảo: khoảng **400 route/bảng** (có thể nâng) và **200 bảng/region/subscription**. Đối chiếu trang *Azure limits*.

## Virtual appliance (NVA) và các điều kiện để chạy được

Khi next hop là **Virtual appliance** (một VM làm router/firewall), phải đủ các điều kiện sau, thiếu một cái là traffic **rớt**:

1. **Bật IP forwarding trên NIC của NVA** (ở Azure): `az network nic update --ip-forwarding true`. Nếu không, Azure sẽ bỏ gói tin có IP đích không phải của NIC.
2. **Bật IP forwarding trong hệ điều hành** (Linux): `sysctl -w net.ipv4.ip_forward=1`.
3. **NVA phải nằm ở subnet khác** với subnet có UDR trỏ tới nó (nếu cùng subnet, gói tin dễ bị lặp vòng).
4. **Đường về cũng phải đi qua NVA**, nếu không sẽ bị **asymmetric routing** (đi qua NVA, về đường khác, firewall stateful sẽ thả gói). Thường phải tạo UDR cho cả hai phía.
5. **NSG** của hai subnet và của NVA phải cho phép traffic đi qua.
6. Muốn NVA ra Internet cho các VM phía sau, NVA cần **SNAT** (Linux: `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`).
7. Với **Azure Firewall**: dùng subnet `AzureFirewallSubnet`, next hop là **Private IP của firewall**, không cần tự bật forwarding.
8. Muốn NVA **chịu lỗi (HA)**: đặt sau **Standard Load Balancer (internal) với HA ports**, next hop trỏ tới **IP frontend của LB**. Hoặc dùng **Route Server + BGP** (phần sau).

## Các tình huống điển hình

| Tình huống | UDR cần tạo |
| --- | --- |
| **Ép traffic ra Internet qua firewall** (force tunneling) | Gắn vào subnet workload: `0.0.0.0/0` → Virtual appliance (IP firewall) |
| **Spoke ↔ spoke qua hub** (peering **không transitive**) | Ở mỗi spoke: prefix spoke kia → Virtual appliance (IP firewall ở hub). Peering ở hub cần bật *Allow forwarded traffic* |
| **Chặn Internet** cho một subnet | `0.0.0.0/0` → **None** (rồi mở ngoại lệ cho các dải cần thiết) |
| **Đưa một dải cụ thể sang on-premises** | Prefix on-prem → Virtual network gateway |
| **Cho dịch vụ Azure đi thẳng, phần còn lại qua firewall** | `Storage` (service tag) → Internet, `0.0.0.0/0` → firewall |

Ví dụ hub-spoke (peering không transitive, nên cần UDR):

```
 spoke1 (10.1.0.0/16)        hub (10.0.0.0/16)         spoke2 (10.2.0.0/16)
 ┌──────────────┐          ┌──────────────────┐        ┌──────────────┐
 │ vm1 10.1.0.4 │◄─peer──►│ Firewall 10.0.0.4│◄─peer─►│ vm2 10.2.0.4 │
 └──────────────┘          └──────────────────┘        └──────────────┘
 rt-spoke1:  10.2.0.0/16 → Virtual appliance 10.0.0.4
 rt-spoke2:  10.1.0.0/16 → Virtual appliance 10.0.0.4
```

Nếu không có hai route trên, vm1 không tới được vm2 vì peering giữa spoke1 và spoke2 không tồn tại (không bắc cầu qua hub).

## Kiểm tra và xử lý sự cố

| Công cụ | Cách dùng |
| --- | --- |
| **Effective routes** | Portal: **VM → Networking → NIC → Help → Effective routes**. CLI: `az network nic show-effective-route-table -g $RG -n <nic> -o table`. Xem route nào **Active**, route nào **Invalid**, nguồn là Default/User/Virtual network gateway |
| **Next hop** (Network Watcher) | Nhập IP nguồn và đích, Azure cho biết next hop thực tế. CLI: `az network watcher show-next-hop -g $RG --vm <vm> --source-ip <ip> --dest-ip <ip>` |
| **Traceroute** | Trên VM: `traceroute -n <ip đích>` (cần cài), thấy chặng đầu là IP NVA là đúng |
| **NSG flow log / IP flow verify** | Kiểm tra NSG có chặn traffic sau khi qua NVA không |

Lỗi hay gặp:

| Hiện tượng | Nguyên nhân thường gặp |
| --- | --- |
| UDR đã tạo nhưng không có tác dụng | Chưa **gắn vào subnet**; hoặc có route **cụ thể hơn** thắng; hoặc đang xem sai NIC |
| Sau khi trỏ `0.0.0.0/0` sang NVA, mất Internet | NVA chưa bật **forwarding** hoặc chưa **SNAT**; NSG chặn; NVA không có đường ra |
| Chỉ một chiều thông, chiều ngược lại không | **Asymmetric routing**: thiếu UDR cho đường về |
| Ping được nhưng TCP không | Firewall stateful thấy gói về qua đường khác, hoặc NSG chặn |
| Route BGP ghi đè mong muốn | Đặt **Propagate gateway routes = No** hoặc dùng prefix dài hơn trong UDR |
| Lỗi khi tạo `0.0.0.0/0` trên **GatewaySubnet** | Không nên gắn route `0.0.0.0/0` vào GatewaySubnet (gateway có thể mất kết nối) |

Lưu ý khác: lưu lượng quản lý của nền tảng tới `168.63.129.16` (DNS, health probe, VM agent) **không bị UDR ảnh hưởng**, nên Run command vẫn chạy được dù đã chặn Internet.

## Tạo bằng Azure CLI (mẫu)

```bash
# Tạo route table, thêm route, gắn vào subnet
az network route-table create -g $RG -n rt-client -l $LOC
az network route-table route create -g $RG --route-table-name rt-client -n to-server \
  --address-prefix 10.30.3.0/24 --next-hop-type VirtualAppliance --next-hop-ip-address 10.30.2.4
az network vnet subnet update -g $RG --vnet-name vnet-rt -n snet-client --route-table rt-client

# Chặn một dải đích
az network route-table route create -g $RG --route-table-name rt-client -n block-x \
  --address-prefix 203.0.113.0/24 --next-hop-type None

# Tắt route học từ BGP
az network route-table update -g $RG -n rt-client --disable-bgp-route-propagation true

# Kiểm tra
az network nic show-effective-route-table -g $RG -n vm-clientVMNic -o table
az network watcher show-next-hop -g $RG --vm vm-client --source-ip 10.30.1.4 --dest-ip 10.30.3.4

# Gỡ khỏi subnet
az network vnet subnet update -g $RG --vnet-name vnet-rt -n snet-client --remove routeTable
```

## Bài tập Route Table

### Bài RT-1. Ép traffic đi qua NVA (Linux router)

**Mục tiêu:** hiểu UDR, next hop Virtual appliance, IP forwarding và đường về.

**Chi phí:** 3 VM B1s + 3 Public IP, làm 1 đến 2 giờ khoảng **$0.1 đến $0.3**. Xoá resource group khi xong.

```
 snet-client 10.30.1.0/24     snet-nva 10.30.2.0/24      snet-server 10.30.3.0/24
 ┌──────────────┐ rt-client  ┌───────────────────┐ rt-server ┌───────────────┐
 │ vm-client    ├───────────►│ vm-nva 10.30.2.4  │◄──────────┤ vm-server     │
 │ 10.30.1.4    │ 10.30.3.0/24│ (ip_forward = 1) │ 10.30.1.0/24│ 10.30.3.4    │
 └──────────────┘            └───────────────────┘           └───────────────┘
```

**Yêu cầu:**

1. Tạo VNet `vnet-rt` `10.30.0.0/16` với 3 subnet như sơ đồ.
2. Tạo 3 VM Ubuntu, mỗi VM có Public IP Standard (để ra Internet cài gói), `--nsg-rule NONE`.
3. Trước khi có UDR: từ `vm-client` chạy `traceroute -n 10.30.3.4` và ghi lại đường đi (đi thẳng, chỉ 1 hop).
4. Bật **IP forwarding** trên NIC của `vm-nva` và trong hệ điều hành.
5. Tạo `rt-client` (`10.30.3.0/24` → Virtual appliance `10.30.2.4`) gắn vào `snet-client`, và `rt-server` (`10.30.1.0/24` → Virtual appliance `10.30.2.4`) gắn vào `snet-server`.
6. Chạy lại `traceroute`: phải thấy hop đầu tiên là `10.30.2.4`.
7. Xem **Effective routes** của NIC `vm-client`: có dòng source **User**, prefix `10.30.3.0/24`, next hop type **Virtual appliance**.
8. **Phá thử:** tắt `ip_forward` trong OS của NVA, `ping 10.30.3.4` phải **thất bại**. Bật lại thì thông. Sau đó xoá `rt-server` khỏi `snet-server` và quan sát (đường về không qua NVA).

**Gợi ý lệnh:**

```bash
RG=rg-rt; LOC=indonesiacentral
az group create -n $RG -l $LOC
az network vnet create -g $RG -n vnet-rt --address-prefixes 10.30.0.0/16 \
  --subnet-name snet-client --subnet-prefixes 10.30.1.0/24
az network vnet subnet create -g $RG --vnet-name vnet-rt -n snet-nva    --address-prefixes 10.30.2.0/24
az network vnet subnet create -g $RG --vnet-name vnet-rt -n snet-server --address-prefixes 10.30.3.0/24

for X in client:snet-client nva:snet-nva server:snet-server; do
  az vm create -g $RG -n vm-${X%%:*} --image Ubuntu2204 --size Standard_B1s \
    --vnet-name vnet-rt --subnet ${X##*:} --public-ip-sku Standard --nsg-rule NONE \
    --admin-username azureuser --generate-ssh-keys
done

# IP forwarding trên NIC của NVA (NIC mặc định tên vm-nvaVMNic) và trong OS
az network nic update -g $RG -n vm-nvaVMNic --ip-forwarding true
az vm run-command invoke -g $RG -n vm-nva --command-id RunShellScript \
  --scripts "sysctl -w net.ipv4.ip_forward=1"

# Cài traceroute trên client rồi kiểm tra
az vm run-command invoke -g $RG -n vm-client --command-id RunShellScript \
  --scripts "apt-get install -y traceroute >/dev/null; traceroute -n -m 4 10.30.3.4"
```

> Dùng `run-command` thay cho SSH nên không cần mở cổng 22. Nếu traceroute không hiện hop NVA thì kiểm tra lại bước forwarding và việc UDR đã **gắn đúng subnet** chưa.

**Câu hỏi suy nghĩ:**

- Vì sao phải có route ở **cả hai** phía (`rt-client` và `rt-server`)?
- Nếu đặt NVA cùng subnet với `vm-client` thì chuyện gì có thể xảy ra?
  - **Đáp án:** traffic **không thông**, không phải "vẫn chạy như cũ". Route table gắn vào **subnet** nên áp dụng cho **mọi VM trong subnet đó, kể cả chính NVA**. `rt-client` có route `10.30.3.0/24 → Virtual appliance` (IP của NVA). Khi `vm-client` gửi gói đến `10.30.3.4`, gói đến NVA, NVA định chuyển tiếp thì tra bảng route của **chính NIC nó**, thấy cùng route đó với next hop là **chính nó**. Gói bị gửi ngược lại cho chính NVA (lặp vòng) hoặc bị bỏ, và **không bao giờ tới `vm-server`**.
  - Dấu hiệu: `ping` hoặc `traceroute` đến `10.30.3.4` bị timeout. Effective routes của NIC NVA cũng có UDR trỏ về chính nó.
  - Cách đúng: đặt NVA ở subnet riêng (`snet-nva`) **không gắn** route table trỏ về nó, như sơ đồ bài. Nếu bắt buộc chung subnet thì phải tránh UDR áp lên NVA (ví dụ không dùng UDR cho prefix mà NVA cần đi tới), điều này rất khó nên không khuyến khích.
- NSG nào cần cho phép traffic để bài chạy được?
  - **Đáp án:** **không cần NSG nào** trong bài này. Các VM tạo với `--nsg-rule NONE` nên NIC và subnet **không có NSG**, và traffic nội bộ VNet (client ↔ NVA ↔ server) không bị lọc.
  - Nếu về sau gắn NSG thì **rule mặc định** `AllowVnetInBound` / `AllowVnetOutBound` đã cho phép traffic trong VNet đi qua. Chỉ phải thêm rule khi có rule **Deny** tự tạo, lúc đó cần cho phép traffic ở NSG của `snet-nva` (vào NVA) và của `snet-server` (vào server).
  - NSG và route table là hai việc khác nhau: route table chọn **đường đi**, NSG quyết định **cho qua hay chặn**.

### Bài RT-2. Chặn Internet bằng next hop None và longest prefix match

**Mục tiêu:** thấy rõ **None**, **longest prefix match** và trạng thái **Invalid** của system route.

**Chi phí:** 1 VM B1s + Public IP, dưới **$0.1**.

**Yêu cầu:**

1. Dùng `vm-client` (hoặc tạo VM mới) có Public IP. Kiểm tra Internet đang thông: `curl -s -m 5 ifconfig.me` trả về một IP.
2. Tạo route table `rt-block` với route `0.0.0.0/0` → **None**, gắn vào subnet của VM.
3. Chạy lại `curl -s -m 5 ifconfig.me`: phải **timeout** (không có kết quả). Xem **Effective routes**: route system `0.0.0.0/0 → Internet` chuyển sang **Invalid**, route User `0.0.0.0/0 → None` là **Active**.
4. Thêm ngoại lệ: route `1.1.1.1/32` → **Internet**. Chạy `curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://1.1.1.1`: phải ra mã HTTP (ví dụ 301). Còn `ifconfig.me` vẫn timeout.
5. Dùng **Network Watcher → Next hop** (hoặc `az network watcher show-next-hop`) với đích `1.1.1.1` và đích `8.8.8.8`, so sánh kết quả (Internet và None).
6. Kiểm tra `az vm run-command invoke` **vẫn chạy được** dù đã chặn Internet. Giải thích vì sao.
7. Dọn dẹp: xoá route table khỏi subnet và xoá resource group.

**Gợi ý lệnh:**

```bash
az network route-table create -g $RG -n rt-block
az network route-table route create -g $RG --route-table-name rt-block -n deny-all \
  --address-prefix 0.0.0.0/0 --next-hop-type None
az network vnet subnet update -g $RG --vnet-name vnet-rt -n snet-client --route-table rt-block

az vm run-command invoke -g $RG -n vm-client --command-id RunShellScript \
  --scripts "curl -s -m 5 ifconfig.me || echo BLOCKED"

az network route-table route create -g $RG --route-table-name rt-block -n allow-1111 \
  --address-prefix 1.1.1.1/32 --next-hop-type Internet
az vm run-command invoke -g $RG -n vm-client --command-id RunShellScript \
  --scripts "curl -s -m 5 -o /dev/null -w '%{http_code}\n' http://1.1.1.1; curl -s -m 5 ifconfig.me || echo BLOCKED"

az network nic show-effective-route-table -g $RG -n vm-clientVMNic -o table
```

**Câu hỏi suy nghĩ:**

- Vì sao `1.1.1.1/32` thắng `0.0.0.0/0` dù cả hai đều khớp?
- Nếu thay `None` bằng NVA có SNAT thì kết quả của `ifconfig.me` là IP nào?
- Route `None` khác NSG deny ở chỗ nào (tầng nào, ảnh hưởng gì đến traffic nội bộ VNet)?

## Tóm tắt nhanh Route Table

- **System route** có sẵn; **UDR** gắn vào **subnet** để đổi đường đi.
- Chọn route theo **longest prefix**, bằng nhau thì **UDR > BGP > System**.
- Next hop: **Virtual appliance** (cần IP forwarding), **Virtual network gateway**, **Virtual network**, **Internet**, **None**.
- NVA cần: forwarding ở NIC **và** OS, subnet riêng, đường về đối xứng, SNAT khi cần ra Internet.
- Kiểm tra bằng **Effective routes** và **Network Watcher → Next hop**.
- Peering **không transitive**: spoke ↔ spoke phải có UDR qua hub.

---

# Azure Route Server

> Phần này tổng hợp từ kiến thức về Azure, không lấy từ slide. Giá, giới hạn và tính năng thay đổi theo thời gian (nhiều tuỳ chọn mới), hãy đối chiếu tài liệu chính thức. Các lệnh trong bài tập **chưa được chạy thử**.

## Tổng quan

- **Azure Route Server** là dịch vụ do Azure quản lý, cho phép **NVA** (router/firewall/SD-WAN) trao đổi route với mạng ảo Azure bằng giao thức **BGP**.
- Không có Route Server thì mỗi lần NVA thay đổi (thêm mạng mới, NVA chết) bạn phải **sửa UDR bằng tay**. Có Route Server thì NVA **tự quảng bá route**, Azure **tự cập nhật bảng định tuyến** của mọi VM trong VNet.
- Route Server chỉ làm **control plane** (trao đổi thông tin route). **Dữ liệu (data plane) không đi qua Route Server**: VM gửi thẳng tới NVA, nên không bị nghẽn cổ chai.

> Ví von: UDR giống **tự đi dán biển chỉ đường** (NVA đổi chỗ phải đi dán lại). Route Server giống **ứng dụng bản đồ tự cập nhật**: NVA báo "tôi đang phụ trách khu 10.99.0.0/16", mọi xe tự đổi đường, NVA hỏng thì tự chuyển hướng.

## Cách hoạt động

```
              BGP (eBGP, multihop)
  vm-nva  ◄─────────────────────────►  Route Server (ASN 65515, 2 instance)
 (ASN 65001)   NVA quảng bá 10.99.0.0/16       │
     ▲                                          │ Azure "lập trình" route vào
     │ dữ liệu đi thẳng tới NVA                 ▼ mọi NIC trong VNet
  vm-test ─────────────────────────────  10.99.0.0/16 → next hop = IP của NVA
```

1. Route Server nằm trong subnet riêng `RouteServerSubnet`, có **2 địa chỉ IP** (hai instance để HA) và ASN cố định **65515**.
2. Bạn tạo **BGP peer** trên Route Server trỏ tới **IP và ASN của NVA**.
3. NVA mở phiên **eBGP** tới **cả hai IP** của Route Server (phải bật **ebgp-multihop** vì không nằm cùng subnet).
4. NVA **quảng bá prefix** của nó (ví dụ mạng SD-WAN, mạng chi nhánh). Route Server **đẩy các prefix đó vào bảng định tuyến của mọi VM** trong VNet với next hop là IP của NVA.
5. Ngược lại, Route Server **quảng bá cho NVA** address space của VNet (và các mạng khác nó biết), nên NVA biết đường về các VM.
6. NVA hỏng hoặc rút route (BGP ngắt) thì route **tự biến mất** khỏi VM sau thời gian hold timer.

## Yêu cầu và giá trị cố định

| Mục | Giá trị |
| --- | --- |
| Subnet | Tên đúng **`RouteServerSubnet`**, tối thiểu **/27** (đề xuất /26 nếu có thể mở rộng) |
| ASN của Route Server | **65515** (cố định, không đổi được) |
| ASN của NVA | Số bất kỳ **không thuộc dải Azure dành riêng** (không dùng 65515 đến 65520, 8074, 8075, 12076 và một số dải đặc biệt) |
| Số peer | Có giới hạn (khoảng vài chục), mỗi peer có giới hạn số route quảng bá (khoảng 1000). Đối chiếu tài liệu |
| Public IP | Cần **Public IP Standard** cho quản lý (bản mới có thể không bắt buộc, kiểm tra khi tạo) |
| NSG/UDR trên `RouteServerSubnet` | **Không hỗ trợ**, đừng gắn |
| Giao thức | **BGP**, eBGP với **multihop** |
| NVA | Phải hỗ trợ BGP (FRR, BIRD, Cisco, Palo Alto, Fortinet...) và cần bật **IP forwarding** như phần Route Table |

## Các thành phần và thuật ngữ

| Thành phần | Ý nghĩa |
| --- | --- |
| **Route Server** | Tài nguyên chính, nằm trong `RouteServerSubnet` |
| **Peer IPs** | Hai IP (instance) của Route Server trong `RouteServerSubnet`, NVA phải peer với **cả hai** |
| **BGP peer (peering)** | Khai báo trên Route Server: tên, **IP của NVA**, **ASN của NVA** |
| **Learned routes** | Route mà Route Server **học được từ NVA** |
| **Advertised routes** | Route mà Route Server **quảng bá cho NVA** |
| **Branch-to-branch** | Tuỳ chọn cho phép Route Server trao đổi route giữa **VPN gateway, ExpressRoute gateway và NVA** (cho phép các chi nhánh nói chuyện với nhau qua Azure). Mặc định tắt |
| **Hold/keepalive timer** | Mặc định Azure dùng keepalive 60 giây và hold 180 giây, nên NVA chết thì khoảng 3 phút sau route mới mất |

## Chọn route khi có nhiều nguồn

Bảng định tuyến của VM có thể có route từ **nhiều nguồn**. Quy tắc giống Route Table:

1. **Longest prefix** thắng trước.
2. Cùng prefix: **UDR > BGP (Route Server, gateway) > System**.
3. Nếu Route Server nhận **cùng một prefix từ nhiều NVA**:
   - **AS-path ngắn hơn** thì được ưu tiên.
   - **AS-path bằng nhau** thì Azure thường lập trình **ECMP** (chia tải giữa nhiều next hop).

Trong **Effective routes**, route học từ Route Server hiện với **Source = Virtual network gateway** và **Next hop IP = IP của NVA**.

## Khi nào dùng Route Server

| Tình huống | Vì sao Route Server hợp |
| --- | --- |
| **SD-WAN hoặc firewall NVA** cần quảng bá nhiều mạng chi nhánh vào Azure | Không phải duy trì hàng chục UDR |
| **NVA HA** (active/active hoặc active/standby) | NVA chết thì BGP rút route, VM tự chuyển sang NVA còn lại |
| **Hub-spoke lớn** | Spoke ở VNet peering nhận route tự động (xem dưới), không cần UDR cho từng spoke |
| **ExpressRoute ↔ VPN transit** | Bật **branch-to-branch** để hai loại kết nối trao đổi route với nhau |
| **Giảm lỗi vận hành** | Route luôn khớp trạng thái thật của NVA |

**Không cần Route Server** nếu chỉ có vài route tĩnh, ít thay đổi (UDR đủ và rẻ hơn), hoặc dùng Azure Firewall (không nói BGP).

Với **VNet peering**: ở hub bật *Allow gateway transit*, ở spoke bật *Use remote gateway or Route Server* thì spoke cũng nhận route từ Route Server (tương tự cách nhận route từ VPN gateway).

## So sánh Route Table (UDR) và Route Server

| | **Route Table (UDR)** | **Route Server** |
| --- | --- | --- |
| Cách tạo route | **Thủ công**, tĩnh | **Động**, học qua BGP từ NVA |
| NVA đổi hoặc hỏng | Phải **sửa tay** | **Tự cập nhật** |
| Phạm vi | Chỉ **subnet được gắn** | **Mọi VM** trong VNet (và spoke qua peering) |
| Chi phí | **Miễn phí** | **Tính tiền theo giờ** (khoảng $330/tháng, đối chiếu trang giá) |
| Yêu cầu NVA | Không | NVA phải hỗ trợ **BGP** |
| Độ phức tạp | Thấp | Cao hơn (BGP, ASN) |
| Ưu tiên khi trùng prefix | **Cao hơn** | Thấp hơn UDR |

Hai thứ **dùng được cùng nhau**: Route Server lo route động, UDR dùng để **ghi đè** những chỗ cần cố định.

## Chi phí và hạn chế

- Tính **theo giờ** từ lúc tạo (khoảng **$0.4 đến $0.5/giờ**, tức khoảng **$330/tháng**) cộng Public IP và VM NVA. Làm lab xong phải **xoá**.
- Tạo mất **khoảng 10 đến 20 phút** (đôi khi hơn).
- Route Server **không chuyển dữ liệu**. Nếu NVA chết mà BGP chưa ngắt thì traffic vẫn bị gửi vào NVA chết trong lúc hold timer chưa hết (khoảng 3 phút).
- Không có NSG/UDR trên `RouteServerSubnet`; NVA không được nằm trong subnet này.
- Có giới hạn số peer, số route và kích thước dải; đối chiếu *Azure limits*.

## Tạo bằng Azure Portal (Create a Route Server)

Tìm **Route Servers** trên Portal (hoặc *Network foundation → Route servers*) rồi chọn **Create**. Trang tạo có 3 tab: **Basics**, **Tags**, **Review + create**.

**Làm trước:** tạo VNet và subnet tên đúng **`RouteServerSubnet`** (tối thiểu **/27**, không gắn NSG/UDR, không đặt VM khác vào). VNet phải **cùng region** với Route Server.

### Tab Basics: giải thích từng ô

| Ô | Ý nghĩa | Chọn trong lab (ví dụ) |
| --- | --- | --- |
| **Subscription** | Subscription tính tiền cho Route Server | `network_thanh` |
| **Resource group** | Nhóm chứa tài nguyên, xoá nhóm là xoá hết (dọn lab dễ) | `bai11` |
| **Name** | Tên Route Server, không đổi được sau khi tạo | `rs-lab` |
| **Region** | Phải **trùng region với VNet** | `Indonesia Central` |
| **Branch-to-branch** | Cho Route Server trao đổi route giữa **VPN gateway, ExpressRoute gateway và NVA** (xem bên dưới) | **Disabled** |
| **Routing Preference** | Cách chọn route khi **cùng prefix** học từ nhiều nguồn (xem bên dưới) | Để mặc định **ExpressRoute** |
| **Route Server capacity** | Số **routing infrastructure unit**: quyết định sức chịu tải (số VM trong VNet và các VNet peer) và tốc độ xử lý cập nhật route | Chọn mức **nhỏ nhất** (thường là 2) |
| **Virtual network** | VNet chứa `RouteServerSubnet`. Sau khi chọn VNet, chọn đúng subnet `RouteServerSubnet` | `vnet-rs` |
| **Public IP address** | **Create new** (tạo mới) hoặc **Use existing** (dùng IP Standard Static có sẵn) | Create new |
| **Public IP address name** | Tên Public IP nếu chọn Create new | `pip-rs` |
| **Public IP address SKU** | Cố định **Standard**, không đổi được | Standard |
| **Assignment** | Cố định **Static**, không đổi được | Static |

#### Branch-to-branch (Disabled / Enabled)

- **Disabled** (mặc định): Route Server chỉ trao đổi route giữa **NVA ↔ VNet**. Route học từ VPN/ExpressRoute gateway **không** được đưa sang NVA và ngược lại.
- **Enabled**: Route Server làm cầu nối cho phép **VPN gateway, ExpressRoute gateway và NVA** học route của nhau. Ví dụ chi nhánh nối VPN nói chuyện được với chi nhánh nối ExpressRoute thông qua Azure.
- Chỉ có tác dụng khi trong VNet **có VPN hoặc ExpressRoute gateway**. Lab chỉ có NVA thì để **Disabled**.
- Có thể **bật hoặc tắt sau** trong trang *Configuration* của Route Server.

#### Routing Preference (ExpressRoute / VPN / ASPath)

Quyết định **ưu tiên route nào** khi **cùng một prefix** được học từ nhiều nguồn khác nhau (ExpressRoute, VPN, NVA qua BGP):

| Lựa chọn | Hành vi |
| --- | --- |
| **ExpressRoute** (mặc định) | Ưu tiên route học qua **ExpressRoute**, rồi mới tới VPN. Hợp khi ExpressRoute là đường chính, VPN dự phòng. Đúng như khung thông báo trên Portal: *"prefer ExpressRoute for the same prefixes advertised over ExpressRoute and VPN"* |
| **VPN** | Ưu tiên route học qua **VPN** trước ExpressRoute |
| **ASPath** | Không ưu tiên theo loại kết nối, mà chọn route có **AS-path ngắn nhất** (đi qua ít AS nhất). Nếu bằng nhau thì chia tải (ECMP) |

Chỉ có ý nghĩa khi có **nhiều nguồn quảng bá cùng prefix**. Lab chỉ có một NVA thì chọn gì cũng **không khác biệt**.

#### Route Server capacity

- Là số **routing infrastructure unit** cấp cho Route Server. Nhiều unit hơn thì chịu được **nhiều VM hơn** trong VNet và các VNet peer, và xử lý cập nhật route tốt hơn.
- Thêm unit thì **tốn thêm tiền** theo giờ. Lab nhỏ chọn mức thấp nhất.
- Có thể đổi sau khi tạo. Giá trị tối thiểu, tối đa và số VM mỗi unit hỗ trợ thay đổi theo thời gian, hãy đối chiếu tài liệu *Azure Route Server scaling*.

#### Public IP address

- Route Server dùng Public IP **Standard, Static** cho mục đích **quản lý** (kết nối với control plane của Azure). **Không** dùng để nhận traffic từ Internet.
- Chọn **Create new** là đơn giản nhất, nhập tên (ví dụ `pip-rs`). Public IP này tính tiền riêng.
- Các ô **SKU** và **Assignment** bị khoá (mờ) vì Azure bắt buộc Standard và Static.

### Sau khi bấm Review + create

1. Kiểm tra lại, bấm **Create**. Việc tạo mất khoảng **10 đến 20 phút**. Tính tiền theo giờ ngay khi tạo (khoảng $330/tháng, xem mục *Chi phí*).
2. Mở Route Server → **Overview** để lấy **ASN (65515)** và **hai Peer IP** (địa chỉ trong `RouteServerSubnet`). Cấu hình NVA phải peer với **cả hai** IP này.
3. Vào mục **Peers** → **Add**:
   - **Name**: tên peer (ví dụ `peer-nva1`).
   - **ASN**: ASN của NVA (ví dụ `65001`, không dùng dải Azure dành riêng).
   - **IPv4 Address**: IP private của NVA (ví dụ `10.40.1.4`).
4. Cấu hình BGP trên NVA (xem mục *Cấu hình NVA mẫu (Ubuntu + FRR)*). Khi phiên BGP lên, mục **Peers** hiện *Learned routes* và *Advertised routes*.
5. Kiểm tra **Effective routes** của NIC một VM trong VNet: phải thấy prefix NVA quảng bá, next hop là IP của NVA.
6. Dọn dẹp ngay khi làm xong: xoá **resource group** (xoá Route Server trước nếu xoá lẻ).

> Tên ô và vị trí mục trên Portal có thể thay đổi theo bản cập nhật (một số tuỳ chọn như *Routing Preference* và *capacity* là tính năng mới). Nếu giao diện khác thì đối chiếu tài liệu chính thức.

## Tạo bằng Azure CLI (mẫu)

```bash
# Subnet bắt buộc tên RouteServerSubnet
az network vnet subnet create -g $RG --vnet-name vnet-rs -n RouteServerSubnet --address-prefixes 10.40.0.0/27

az network public-ip create -g $RG -n pip-rs --sku Standard --allocation-method Static
SUBNET_ID=$(az network vnet subnet show -g $RG --vnet-name vnet-rs -n RouteServerSubnet --query id -o tsv)
az network routeserver create -g $RG -n rs-lab -l $LOC --hosted-subnet $SUBNET_ID --public-ip-address pip-rs

# Lấy ASN và 2 peer IP của Route Server
az network routeserver show -g $RG -n rs-lab --query "{asn:virtualRouterAsn, ips:virtualRouterIps}" -o jsonc

# Khai báo peer là NVA (IP private và ASN của NVA)
az network routeserver peering create -g $RG --routeserver rs-lab -n peer-nva1 \
  --peer-ip 10.40.1.4 --peer-asn 65001

# Xem route
az network routeserver peering list-learned-routes     -g $RG --routeserver rs-lab -n peer-nva1
az network routeserver peering list-advertised-routes  -g $RG --routeserver rs-lab -n peer-nva1

# Bật branch-to-branch (nếu có VPN/ExpressRoute gateway)
az network routeserver update -g $RG -n rs-lab --allow-b2b-traffic true
```

## Cấu hình NVA mẫu (Ubuntu + FRR)

FRR là phần mềm router mã nguồn mở, dùng để mô phỏng NVA:

```bash
apt-get update -y && apt-get install -y frr
sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons
sysctl -w net.ipv4.ip_forward=1
# Tạo mạng giả 10.99.0.0/16 để quảng bá (interface dummy)
ip link add dummy0 type dummy; ip addr add 10.99.0.1/16 dev dummy0; ip link set dummy0 up
systemctl restart frr; sleep 5

vtysh -c 'configure terminal' \
  -c 'router bgp 65001' \
  -c 'no bgp ebgp-requires-policy' \
  -c 'neighbor 10.40.0.4 remote-as 65515' -c 'neighbor 10.40.0.4 ebgp-multihop 255' \
  -c 'neighbor 10.40.0.5 remote-as 65515' -c 'neighbor 10.40.0.5 ebgp-multihop 255' \
  -c 'address-family ipv4 unicast' -c 'network 10.99.0.0/16' \
  -c 'end' -c 'write memory'
vtysh -c 'show ip bgp summary'
```

Giải thích các dòng quan trọng:

| Dòng | Ý nghĩa |
| --- | --- |
| `remote-as 65515` | ASN của Route Server |
| `ebgp-multihop 255` | Bắt buộc, vì Route Server không nằm trong cùng subnet với NVA |
| `no bgp ebgp-requires-policy` | FRR mới mặc định **không trao đổi route** nếu eBGP chưa có route-map, dòng này tắt yêu cầu đó (thiếu là BGP lên nhưng không có route) |
| `network 10.99.0.0/16` | Prefix quảng bá, phải có sẵn trong bảng route của NVA (nhờ interface `dummy0`) |
| IP `10.40.0.4`, `10.40.0.5` | **Hai peer IP của Route Server** (lấy từ `virtualRouterIps`), có thể khác với ví dụ này |

> Interface `dummy0` **không bền** qua khởi động lại VM. Reboot thì phải tạo lại.

## Bài tập Route Server

### Bài RS-1. Dựng Route Server, peer với NVA và xem route tự xuất hiện

**Mục tiêu:** hiểu luồng BGP giữa NVA và Route Server, và cách VM tự học route.

**Chi phí:** Route Server khoảng **$0.45/giờ**, 2 VM B1s, Public IP. Làm 2 giờ khoảng **$1**. **Xoá ngay khi xong.**

```
 vnet-rs 10.40.0.0/16
 ├─ RouteServerSubnet 10.40.0.0/27   (Route Server: 10.40.0.4, 10.40.0.5, ASN 65515)
 ├─ snet-nva          10.40.1.0/24   (vm-nva1, ASN 65001, quảng bá 10.99.0.0/16)
 └─ snet-vm           10.40.2.0/24   (vm-test, chỉ dùng để quan sát route)
```

**Yêu cầu:**

1. Tạo VNet `vnet-rs` với `RouteServerSubnet` (`/27`), `snet-nva`, `snet-vm`.
2. Tạo Route Server `rs-lab` (kèm Public IP Standard). Chờ tạo xong, ghi lại **ASN** và **hai peer IP**.
3. Tạo `vm-nva1` (Ubuntu) trong `snet-nva` và `vm-test` trong `snet-vm`. Bật **IP forwarding** trên NIC của `vm-nva1`.
4. **Trước khi peer:** xem **Effective routes** của NIC `vm-test`: **chưa có** prefix `10.99.0.0/16`.
5. Cài **FRR** trên `vm-nva1` theo mẫu (ASN 65001, quảng bá `10.99.0.0/16`, đúng hai peer IP của bạn).
6. Tạo **BGP peer** `peer-nva1` trên Route Server với IP `vm-nva1` và ASN `65001`.
7. Kiểm tra phiên BGP: `vtysh -c 'show ip bgp summary'` trên NVA phải ra trạng thái **Established** (cả hai neighbor). Chạy `list-learned-routes` trên Route Server: phải thấy `10.99.0.0/16`.
8. Xem lại **Effective routes** của `vm-test`: có dòng `10.99.0.0/16`, **Source = Virtual network gateway**, **Next hop IP = IP của vm-nva1**.
9. Từ `vm-test` chạy `ping -c 3 10.99.0.1` (địa chỉ gán trên `dummy0`), phải có trả lời.
10. **Mô phỏng sự cố:** trên NVA chạy `systemctl stop frr`. Chờ khoảng **3 phút** rồi xem lại Effective routes: route `10.99.0.0/16` **biến mất**. Bật lại `systemctl start frr`, route trở lại. Ghi nhận thời gian.
11. Dọn dẹp: xoá resource group.

**Gợi ý lệnh:**

```bash
RG=rg-rs; LOC=indonesiacentral
az group create -n $RG -l $LOC
az network vnet create -g $RG -n vnet-rs --address-prefixes 10.40.0.0/16 \
  --subnet-name RouteServerSubnet --subnet-prefixes 10.40.0.0/27
az network vnet subnet create -g $RG --vnet-name vnet-rs -n snet-nva --address-prefixes 10.40.1.0/24
az network vnet subnet create -g $RG --vnet-name vnet-rs -n snet-vm  --address-prefixes 10.40.2.0/24

az network public-ip create -g $RG -n pip-rs --sku Standard --allocation-method Static
SUBNET_ID=$(az network vnet subnet show -g $RG --vnet-name vnet-rs -n RouteServerSubnet --query id -o tsv)
az network routeserver create -g $RG -n rs-lab -l $LOC --hosted-subnet $SUBNET_ID --public-ip-address pip-rs
az network routeserver show -g $RG -n rs-lab --query "{asn:virtualRouterAsn, ips:virtualRouterIps}" -o jsonc

az vm create -g $RG -n vm-nva1 --image Ubuntu2204 --size Standard_B1s --vnet-name vnet-rs --subnet snet-nva \
  --public-ip-sku Standard --nsg-rule NONE --admin-username azureuser --generate-ssh-keys
az vm create -g $RG -n vm-test --image Ubuntu2204 --size Standard_B1s --vnet-name vnet-rs --subnet snet-vm \
  --public-ip-sku Standard --nsg-rule NONE --admin-username azureuser --generate-ssh-keys
az network nic update -g $RG -n vm-nva1VMNic --ip-forwarding true

NVA_IP=$(az vm show -d -g $RG -n vm-nva1 --query privateIps -o tsv)
az network routeserver peering create -g $RG --routeserver rs-lab -n peer-nva1 --peer-ip $NVA_IP --peer-asn 65001

az network nic show-effective-route-table -g $RG -n vm-testVMNic -o table
```

Chạy script FRR trên NVA bằng Run command (lưu phần "Cấu hình NVA mẫu" thành file `nva1.sh`, sửa đúng peer IP):

```bash
az vm run-command invoke -g $RG -n vm-nva1 --command-id RunShellScript --scripts @nva1.sh
```

**Câu hỏi suy nghĩ:**

- Vì sao NVA phải peer với **cả hai** IP của Route Server?
  - **Đáp án:** Route Server chạy trên **hai instance** (hai IP, ví dụ `10.40.0.4` và `10.40.0.5`) để có tính sẵn sàng cao. Mỗi instance là một BGP speaker **độc lập**, và phiên BGP là **riêng cho từng instance**.
  - Nếu NVA chỉ peer với một IP, khi instance đó bảo trì hoặc nâng cấp (Azure làm định kỳ), phiên rớt, route bị rút và traffic mất. Peer cả hai thì một instance ngừng, instance còn lại vẫn giữ route.
  - Azure yêu cầu peer với **cả hai**. Kết quả đúng là `show ip bgp summary` có **2 neighbor đều có số ở cột `State/PfxRcd`**.
- Vì sao cần `ebgp-multihop`?
  - **Đáp án:** Với eBGP, mặc định gói BGP gửi đi có **TTL = 1**, tức chỉ chấp nhận peer **nối trực tiếp** cùng một mạng L2.
  - NVA nằm ở `snet-nva` còn Route Server nằm ở `RouteServerSubnet`, hai subnet khác nhau, gói phải đi qua router ảo của Azure nên **không còn là nối trực tiếp**. TTL = 1 làm gói bị loại, phiên không lên được (kẹt ở trạng thái `Active`).
  - `ebgp-multihop` tăng TTL cho phép peer ở xa nhiều hop. Lab dùng `255` cho đơn giản, giá trị nhỏ như `2` cũng đủ.
- Route học từ NVA có tác dụng với `vm-test` dù `vm-test` **không nằm cùng subnet** với NVA. Vì sao?
  - **Đáp án:** Route Server **không gắn route vào từng subnet** như UDR. Nó **lập trình route trực tiếp vào mọi NIC** trong VNet. Vì vậy mọi VM trong VNet, ở bất kỳ subnet nào, đều có dòng `10.99.0.0/16 → IP của NVA` trong Effective routes.
  - Next hop là **IP của NVA**, mà IP này nằm trong VNet nên `vm-test` đến được bằng system route `10.40.0.0/16 → Virtual network`. NVA không cần chung subnet với VM nào.
  - Đây là điểm khác UDR: UDR chỉ có tác dụng với subnet được gắn, còn route từ Route Server áp dụng cho **cả VNet** (và các VNet peer có bật gateway transit và use remote Route Server).
- Nếu bạn tạo thêm UDR `10.99.0.0/16 → None` gắn vào `snet-vm`, route nào thắng?
  - **Đáp án:** **UDR thắng**. Hai route cùng prefix `/16`, nên xét nguồn: **UDR > BGP > System**.
  - Trong Effective routes của `vm-test`, route BGP `10.99.0.0/16` chuyển sang **Invalid**, route User `10.99.0.0/16 → None` là **Active**. `ping 10.99.0.1` từ `vm-test` bị **chặn** (traffic bị bỏ).
  - Chỉ **`snet-vm`** bị ảnh hưởng. Các subnet khác không gắn UDR vẫn dùng route BGP bình thường. Gỡ UDR ra thì route BGP quay lại Active.

### Bài RS-2. Hai NVA: ECMP, AS-path prepend và failover

**Mục tiêu:** hiểu cách Route Server chọn route khi có nhiều NVA, và failover bằng BGP.

**Chi phí:** như RS-1 cộng thêm 1 VM, khoảng **$1.2** cho 2 đến 3 giờ. Làm tiếp trên hạ tầng của RS-1.

**Yêu cầu:**

1. Tạo thêm `vm-nva2` trong `snet-nva`, bật IP forwarding trên NIC, cài FRR với **ASN 65002**, cũng quảng bá `10.99.0.0/16` (dùng IP khác trên dummy, ví dụ `10.99.0.2/16`). Tạo peer `peer-nva2` trên Route Server.
2. Xem **Effective routes** của `vm-test`: prefix `10.99.0.0/16` phải có **hai next hop** (IP của nva1 và nva2), tức **ECMP**.
3. Trên `vm-nva2` cấu hình **AS-path prepend** để route của nva2 kém ưu tiên hơn:

   ```
   route-map PREPEND permit 10
    set as-path prepend 65002 65002
   router bgp 65002
    address-family ipv4 unicast
     neighbor 10.40.0.4 route-map PREPEND out
     neighbor 10.40.0.5 route-map PREPEND out
   ```

   Sau khi áp dụng (có thể cần `clear ip bgp * out` hoặc đợi), Effective routes chỉ còn **một next hop** là nva1.
4. **Failover:** `systemctl stop frr` trên `vm-nva1`. Chờ khoảng 3 phút, route chuyển sang nva2.
5. Bật lại FRR trên nva1: route quay về nva1 (AS-path ngắn hơn).
6. **Thêm UDR:** tạo route table `10.99.0.0/16` → Virtual appliance (IP nva2) gắn vào `snet-vm`. Quan sát: UDR **thắng** route BGP cùng prefix. Gỡ UDR sau khi quan sát.
7. Ghi lại một bảng: tình huống, route trong Effective routes, ai phục vụ traffic.
8. Dọn dẹp: xoá resource group.

**Câu hỏi suy nghĩ:**

- ECMP giúp được gì và có rủi ro gì với firewall stateful (đường đi và đường về khác NVA)?
  - **Giúp được gì:** khi hai NVA quảng bá **cùng prefix với AS-path bằng nhau**, Azure lập trình **cả hai next hop** vào bảng route và **chia tải theo từng luồng** (flow, băm theo 5-tuple). Kết quả là chạy **active/active**: băng thông cộng dồn của cả hai NVA, một NVA chết thì các luồng còn lại vẫn đi qua NVA kia.
  - **Rủi ro với firewall stateful:** firewall stateful lưu **bảng phiên (session)** cho từng kết nối. Nếu gói **đi** được băm sang NVA1 nhưng gói **về** lại băm sang NVA2 (**asymmetric routing**), NVA2 không có phiên đó nên **thả gói**, kết nối treo.
  - **Cách giảm rủi ro:** (1) bật **SNAT** trên NVA để gói về buộc quay lại đúng NVA đã xử lý gói đi; (2) dùng **active/standby** bằng AS-path prepend (đúng bước 3 của bài này) để chỉ một NVA nhận traffic; (3) NVA có tính năng **đồng bộ phiên** giữa các node; (4) dùng **Standard Load Balancer (HA ports)**, vì LB dùng băm đối xứng giữ hai chiều của một luồng trên cùng một NVA.
- Prepend AS-path có tác dụng với route **đi vào VM** hay route **đi ra NVA**? Vì sao ở đây dùng `out` hướng về Route Server?
  - **Đáp án:** tác động lên route **nằm trong bảng route của VM**, tức hướng **VM → NVA**. NVA2 nối thêm `65002 65002` vào AS-path của route `10.99.0.0/16` mà nó **gửi cho Route Server**. Route Server so sánh AS-path của cùng một prefix từ nhiều NVA: path của NVA2 dài hơn (3 AS so với 1 AS của NVA1) nên **kém ưu tiên**, và Route Server chỉ lập trình next hop là NVA1 vào các VM.
  - **Vì sao dùng `out`:** `out` là chính sách áp lên **các route NVA2 quảng bá đi** về phía Route Server (`neighbor 10.40.0.4/5 route-map PREPEND out`). Cần prepend đúng ở chỗ Route Server **nhận** route thì nó mới thấy path dài hơn. Nếu dùng `in` thì chỉ thay đổi cách NVA2 xử lý route nhận từ Route Server (như prefix của VNet), **không** ảnh hưởng việc VM chọn NVA nào.
  - **Không ảnh hưởng:** đường **đi ra của NVA** (NVA tự chọn đường của nó), và không chặn hẳn NVA2: nếu NVA1 chết thì route của NVA2 vẫn được dùng (failover).
- Nếu NVA chết mà BGP chưa ngắt (trong 3 phút hold timer), traffic ra sao, và cách giảm thời gian này là gì (gợi ý: BFD, timer ngắn hơn nếu NVA hỗ trợ)?
  - **Traffic ra sao:** Route Server **vẫn tin NVA còn sống** nên vẫn giữ route và lập trình next hop là NVA đã chết. VM tiếp tục gửi traffic vào đó và gói bị **bỏ (black hole)**: timeout, kết nối treo, cho đến khi hold timer hết (mặc định khoảng **180 giây**) thì route mới bị rút và VM chuyển sang NVA còn lại (hoặc mất route nếu không còn NVA nào).
  - **Lưu ý:** nếu chỉ **dừng dịch vụ FRR êm** (`systemctl stop frr`) thì phiên TCP thường được đóng ngay nên route có thể mất sớm hơn 3 phút. Hold timer mới thực sự quyết định khi NVA **sập đột ngột** (VM crash, mất mạng, deallocate).
  - **Cách giảm thời gian:**
    - **Giảm keepalive và hold timer** phía NVA (FRR: `neighbor <ip> timers 10 30`). Hold time thương lượng theo giá trị **nhỏ hơn** của hai phía, nhưng Azure có thể giới hạn mức tối thiểu nên cần đối chiếu tài liệu.
    - **BFD** (Bidirectional Forwarding Detection): phát hiện lỗi trong vài trăm mili giây đến vài giây. Chỉ dùng được nếu cả NVA và Route Server đều hỗ trợ, đối chiếu tài liệu hiện tại.
    - Chạy **nhiều NVA ECMP** để khi một NVA chết chỉ mất một phần luồng.
    - Dùng **script health check** trên NVA: khi dịch vụ chính (firewall, SD-WAN) lỗi thì chủ động rút route BGP (ví dụ shutdown phiên hoặc ngừng quảng bá), không đợi hold timer.
- So với giải pháp **Standard Load Balancer (HA ports) + UDR**, ưu và nhược điểm của Route Server là gì?
  - **Ưu điểm của Route Server:**
    - Route **động**: NVA quảng bá thêm mạng mới thì VM tự nhận, **không phải sửa UDR** bằng tay.
    - Hợp khi có **nhiều prefix** (SD-WAN, nhiều chi nhánh), và hỗ trợ trao đổi route với VPN/ExpressRoute (**branch-to-branch**).
    - Áp dụng cho **mọi VM trong VNet** (và spoke qua peering) mà không cần gắn route table vào từng subnet.
    - Không có thêm một "hop" Load Balancer ở giữa, và có thể **ECMP** nhiều NVA.
  - **Nhược điểm của Route Server:**
    - **Failover chậm** (tới khoảng 3 phút do hold timer), trong khi LB phát hiện lỗi bằng **health probe** trong khoảng vài giây.
    - **Đắt hơn nhiều** (khoảng $330/tháng, chưa tính Public IP) so với Load Balancer Standard.
    - NVA **bắt buộc hỗ trợ BGP**, cấu hình phức tạp hơn (ASN, peer, multihop).
    - ECMP dễ gây **asymmetric routing** với firewall stateful, còn LB HA ports băm đối xứng nên giữ hai chiều của luồng trên cùng NVA.
    - Giới hạn về số peer và số route.
  - **Chọn nhanh:** ít route, cần **HA đơn giản, failover nhanh, rẻ**, firewall stateful thì **LB (HA ports) + UDR**. Nhiều route thay đổi liên tục, NVA là SD-WAN/router nói BGP thì **Route Server**.

## Tóm tắt nhanh Route Server

- **Route Server** = dịch vụ **BGP** của Azure: NVA **quảng bá route**, Azure **tự cập nhật** bảng route của **mọi VM** trong VNet.
- Subnet bắt buộc **`RouteServerSubnet`** (≥ /27), ASN **65515**, có **2 IP**, NVA phải peer với **cả hai** và bật **ebgp-multihop**.
- **Chỉ control plane**: dữ liệu đi thẳng VM → NVA, không qua Route Server.
- Ưu tiên: **longest prefix**, rồi **UDR > BGP > System**; cùng prefix nhiều NVA thì **AS-path ngắn** thắng, bằng nhau thì **ECMP**.
- NVA chết thì route biến mất sau hold timer (khoảng 3 phút).
- **Tốn tiền theo giờ** (khoảng $330/tháng) nên lab xong phải **xoá**.

---

# Azure Private Endpoint (Private Link)

> Phần này tổng hợp từ kiến thức về Azure, không lấy từ slide. Giá, giới hạn và tính năng thay đổi theo thời gian, hãy đối chiếu tài liệu chính thức. Các lệnh trong bài tập **chưa được chạy thử**.

## Tổng quan

- **Private Endpoint (PE)** là một **NIC có IP private lấy từ subnet của bạn**, nối tới **một tài nguyên PaaS cụ thể** (Storage, SQL, Key Vault, Cosmos DB, ACR, App Service...) hoặc tới dịch vụ của chính bạn qua Private Link Service.
- Traffic đi trong **backbone của Microsoft**, không qua Internet công cộng. Dịch vụ đích có thể **tắt hẳn truy cập public**.
- Ba khái niệm hay bị lẫn:

| Tên | Vai trò |
| --- | --- |
| **Private Link** | Tên công nghệ chung |
| **Private Endpoint** | Phía **người dùng** (consumer): điểm vào private trong VNet của bạn |
| **Private Link Service** | Phía **nhà cung cấp** (provider): đặt dịch vụ của mình sau **Standard Load Balancer** để người khác tạo PE tới |

```
 VM (10.0.1.4) ──► Private Endpoint (10.0.2.5) ═ Microsoft backbone ═► Storage account
      VNet của bạn                                              (public access: Disabled)
```

> Ví von: Service Endpoint giống **đi cổng chính nhưng có lối riêng trên đường đi**. Private Endpoint giống **mở một cửa riêng ngay trong nhà bạn** thông thẳng vào đúng căn phòng cần gặp.

## Các thành phần

| Thành phần | Ý nghĩa |
| --- | --- |
| **Private endpoint** | Tài nguyên chính, nằm trong một subnet |
| **NIC của PE** | Azure tạo tự động, **chỉ đọc**, giữ IP private của PE |
| **Private Link resource** | Tài nguyên đích (ví dụ một storage account) |
| **Target sub-resource (group ID)** | Phần cụ thể của đích: Storage có `blob`, `file`, `queue`, `table`, `web`, `dfs`; SQL là `sqlServer`; Key Vault là `vault`; ACR là `registry` |
| **Private DNS zone** | Phân giải tên dịch vụ về IP private của PE |
| **Connection state** | `Approved`, `Pending`, `Rejected`, `Disconnected` |

> **Một PE chỉ phục vụ một sub-resource.** Storage cần dùng cả blob và file thì phải tạo **hai PE**.

## Tạo bằng Azure Portal (Create a private endpoint)

Tìm **Private endpoints** (*Network foundation → Private Link → Private endpoints*) rồi chọn **Create**. Wizard có các tab sau.

### Tab Basics

| Ô | Ý nghĩa |
| --- | --- |
| **Subscription** | Subscription tính tiền cho PE |
| **Resource group** | Nhóm chứa PE (không bắt buộc cùng nhóm với tài nguyên đích) |
| **Name** | Tên PE |
| **Network Interface Name** | Tên NIC mà Azure tạo cho PE |
| **Region** | Phải **trùng region với VNet** chứa subnet. Tài nguyên đích có thể ở region khác |

### Tab Resource

| Ô | Ý nghĩa |
| --- | --- |
| **Connection method** | **Connect to an Azure resource in my directory**: chọn từ danh sách (cùng tenant). **Connect to an Azure resource by resource ID or alias**: nhập ID hoặc alias (tài nguyên của tenant khác, hoặc Private Link Service) |
| **Resource type** | Loại tài nguyên, ví dụ `Microsoft.Storage/storageAccounts` |
| **Resource** | Tài nguyên cụ thể |
| **Target sub-resource** | Sub-resource cần nối (`blob`, `file`, `sqlServer`, `vault`...) |

### Tab Virtual Network

| Ô | Ý nghĩa |
| --- | --- |
| **Virtual network** và **Subnet** | Nơi đặt NIC của PE (không dùng `GatewaySubnet`) |
| **Private IP configuration** | **Dynamically allocate IP address** (mặc định) hoặc **Statically allocate IP address**. Chọn static nếu có rule firewall dựa trên IP |
| **Application security group** | Tuỳ chọn, gắn NIC của PE vào ASG để dùng trong rule NSG |

Subnet còn có tuỳ chọn **Private endpoint network policy** (xem mục *Network policy* bên dưới).

### Tab DNS

| Ô | Ý nghĩa |
| --- | --- |
| **Integrate with private DNS zone** | **Yes**: Azure tạo (hoặc dùng lại) Private DNS zone, link vào VNet và tạo A record tự động. **No**: bạn tự lo DNS |
| **Subscription**, **Resource group**, **Private DNS zone** | Nơi đặt zone và tên zone (ví dụ `privatelink.blob.core.windows.net`) |

Chọn **Yes** là cách đơn giản nhất cho lab. Tab **Tags** rồi **Review + create** như thường lệ.

## DNS (phần quan trọng nhất)

**Tạo PE xong mà DNS sai thì PE vô dụng.** Cách hoạt động với storage tên `mystorage`:

```
 mystorage.blob.core.windows.net
      │  CNAME
      ▼
 mystorage.privatelink.blob.core.windows.net
      │  Private DNS zone (đã link vào VNet)  →  A record
      ▼
 10.0.2.5   (IP private của PE)
```

1. Tên public `mystorage.blob.core.windows.net` là một **CNAME** trỏ tới `mystorage.privatelink.blob.core.windows.net`.
2. VNet có **Private DNS zone `privatelink.blob.core.windows.net`** (đã link vào VNet) với A record `mystorage → 10.0.2.5` thì client nhận **IP private**.
3. Không có zone (hoặc chưa link) thì tên phân giải ra **IP public**. Traffic đi đường public, nếu đã tắt public access thì **bị chặn**.

Tên zone của một số dịch vụ (đối chiếu tài liệu khi dùng):

| Dịch vụ | Private DNS zone |
| --- | --- |
| Blob | `privatelink.blob.core.windows.net` |
| File | `privatelink.file.core.windows.net` |
| Queue / Table | `privatelink.queue.core.windows.net` / `privatelink.table.core.windows.net` |
| Data Lake Storage (dfs) | `privatelink.dfs.core.windows.net` |
| Azure SQL Database | `privatelink.database.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Cosmos DB (SQL API) | `privatelink.documents.azure.com` |
| Container Registry | `privatelink.azurecr.io` |
| App Service / Functions | `privatelink.azurewebsites.net` |
| Service Bus / Event Hubs | `privatelink.servicebus.windows.net` |

Các điểm cần nhớ:

- Zone phải có **Virtual network link** tới **mọi VNet** cần phân giải.
- **Hub-spoke:** thường đặt zone ở một nơi và link vào hub và các spoke, hoặc dùng DNS tập trung ở hub.
- **DNS tuỳ chỉnh trong VNet:** DNS server đó phải **forward** truy vấn `privatelink.*` về **`168.63.129.16`** (DNS của Azure, chỉ truy cập được từ bên trong Azure).
- **On-prem:** không gọi được `168.63.129.16`. Dùng **Azure DNS Private Resolver** (inbound endpoint) hoặc một DNS forwarder đặt trong Azure, rồi đặt **conditional forwarder** từ DNS on-prem tới đó.
- Kiểm tra nhanh trên VM: `nslookup mystorage.blob.core.windows.net` phải ra IP **private**.

## Network policy của subnet (NSG và UDR cho PE)

Mặc định PE **bỏ qua NSG và UDR** của subnet. Tuỳ chọn **Private endpoint network policy** trên subnet quyết định điều này (đã nêu ở phần *Network Policy for Private Endpoints* phía trên):

| Giá trị | NSG áp dụng | UDR áp dụng |
| --- | --- | --- |
| Disabled (mặc định) | Không | Không |
| Network security groups | **Có** | Không |
| Route tables | Không | **Có** |
| Enabled | **Có** | **Có** |

- Khi bật UDR, Azure thêm route **/32** tới IP của PE, nhờ đó ép traffic tới PE đi qua firewall (hub-spoke).
- Chỉ tác động lên traffic **đến** PE, các tài nguyên khác trong subnet vẫn theo NSG/UDR bình thường.

## Bảo mật

- **Tắt Public network access** trên tài nguyên đích. Nếu không, PE chỉ **thêm một đường vào** chứ không đóng đường public.
- PE ánh xạ tới **một instance cụ thể**, không phải cả loại dịch vụ. Khác với Service Endpoint, bạn không dùng nó để đẩy dữ liệu sang storage account của người khác, nên giúp chống **rò rỉ dữ liệu (data exfiltration)**.
- PE là **một chiều**: client trong VNet gọi dịch vụ. Dịch vụ **không** chủ động gọi vào VNet của bạn.
- **Phê duyệt kết nối:** nếu bạn có quyền trên tài nguyên đích thì kết nối tự **Approved**. Nếu tài nguyên thuộc người khác hoặc tenant khác thì ở trạng thái **Pending** đến khi chủ tài nguyên duyệt (xem trang **Pending connections**).
- **Phân quyền:** cần quyền tạo PE (`Microsoft.Network/privateEndpoints/write`) ở phía mạng, và quyền kết nối trên tài nguyên đích.
- Dùng **NSG** (khi đã bật network policy) để giới hạn subnet nào được truy cập PE.

## Truy cập PE từ đâu

| Nguồn | Có được không |
| --- | --- |
| Cùng VNet | **Được**, trực tiếp |
| VNet khác qua **VNet peering** (kể cả khác region) | **Được**, nhưng phải giải quyết **DNS** cho VNet đó |
| **On-prem** qua VPN hoặc ExpressRoute | **Được**, cần DNS forwarder như mục DNS |
| Internet | Không (IP private) |

- PE phải **cùng region với VNet**, tài nguyên đích có thể ở **region khác**.
- Không đặt PE trong `GatewaySubnet`.

## So sánh Private Endpoint và Service Endpoint

| | **Private Endpoint** | **Service Endpoint** |
| --- | --- | --- |
| IP của dịch vụ | **IP private** trong VNet của bạn | Vẫn là **IP public** của dịch vụ |
| Truy cập từ on-prem | **Được** | **Không** |
| Phạm vi | **Một tài nguyên cụ thể** | Cả loại dịch vụ trong region |
| Chống exfiltration | **Tốt** | Kém hơn |
| Phụ thuộc DNS | **Có** (bắt buộc cấu hình) | Không |
| Chi phí | **Có tính tiền** | Miễn phí |
| Độ phức tạp | Cao hơn | Đơn giản |

Hai cái **dùng được cùng nhau** nhưng thường chọn một: cần truy cập từ on-prem hoặc cần khoá chặt từng tài nguyên thì chọn PE, chỉ cần đơn giản và miễn phí trong cùng VNet thì chọn Service Endpoint.

## Private Link Service (phía nhà cung cấp)

Dùng khi **bạn muốn công bố dịch vụ của mình** cho VNet khác (kể cả tenant khác) qua PE:

- Dịch vụ phải nằm sau **Standard Load Balancer**. Private Link Service gắn vào **frontend IP** của LB đó.
- Khai báo **NAT IP** (địa chỉ nguồn khách hàng sẽ thấy phía backend), **visibility** (ai được thấy) và **auto-approval** (subscription nào được duyệt tự động).
- Người dùng tạo PE bằng **resource ID hoặc alias** của Private Link Service.

## Chi phí (tham khảo, đối chiếu trang giá của Azure)

- Tính **theo giờ** cho mỗi PE: khoảng **$0.01/giờ**, tức khoảng **$7 đến $8/tháng**.
- Cộng **phí dữ liệu qua PE**: khoảng **$0.01/GB** (cả hai chiều).
- Zone Private DNS tính phí nhỏ theo zone và theo số truy vấn.

## Lưu ý và lỗi hay gặp

| Triệu chứng | Nguyên nhân thường gặp |
| --- | --- |
| `nslookup` ra **IP public** | Chưa có Private DNS zone, chưa **link zone vào VNet**, hoặc DNS tuỳ chỉnh chưa forward về `168.63.129.16` |
| Kết nối bị **403 hoặc timeout** dù đã có PE | Client vẫn đi đường public (DNS sai) trong khi public access đã tắt. Hoặc NSG/UDR chặn (khi đã bật network policy) |
| Trạng thái **Pending** | Chưa được chủ tài nguyên đích duyệt |
| Trạng thái **Disconnected** | Tài nguyên đích đã bị xoá hoặc kết nối bị từ chối |
| Chỉ blob chạy, file không chạy | Storage cần **PE riêng cho từng sub-resource** |
| Không đổi được IP của PE | NIC của PE chỉ đọc. Muốn đổi IP thì xoá và tạo lại PE (hoặc dùng IP static ngay từ đầu) |

Các lưu ý khác:

- **Azure SQL:** với PE, kết nối đi theo chế độ **proxy** qua cổng 1433.
- **App Service:** PE chỉ lo traffic **vào** ứng dụng. Traffic **ra** của app cần **VNet integration**.
- Có giới hạn số PE theo VNet và theo subscription. Đối chiếu *Azure limits*.

## Kiểm tra và xử lý sự cố

```bash
# Trên VM trong VNet
nslookup mystorage.blob.core.windows.net                 # phải ra 10.x.x.x
nslookup mystorage.blob.core.windows.net 168.63.129.16   # hỏi thẳng DNS Azure
curl -s -o /dev/null -w "%{http_code} %{remote_ip}\n" https://mystorage.blob.core.windows.net/
```

Cột `remote_ip` của `curl` cho biết traffic đi vào **IP private của PE** hay IP public.

Trên Portal:

- Trang **Private endpoints**: xem **Connection state**, IP, sub-resource.
- **Effective routes** của NIC VM: có route `/32` tới PE khi đã bật network policy cho UDR.
- **Network Watcher → Connection troubleshoot** và **Next hop**.
- Trang **Private DNS zone → Virtual network links**: xác nhận VNet đã được link.

## Tạo bằng Azure CLI (mẫu)

```bash
RG=rg-pe; LOC=indonesiacentral
az group create -n $RG -l $LOC
az network vnet create -g $RG -n vnet-pe --address-prefixes 10.50.0.0/16 \
  --subnet-name snet-pe --subnet-prefixes 10.50.1.0/24

# Storage account, tắt truy cập public
ST=stpe$RANDOM
az storage account create -g $RG -n $ST -l $LOC --sku Standard_LRS --public-network-access Disabled
ST_ID=$(az storage account show -g $RG -n $ST --query id -o tsv)

# Private endpoint cho sub-resource blob
az network private-endpoint create -g $RG -n pe-blob --vnet-name vnet-pe --subnet snet-pe \
  --private-connection-resource-id $ST_ID --group-id blob --connection-name conn-blob

# Private DNS zone, link vào VNet, tạo A record tự động
az network private-dns zone create -g $RG -n privatelink.blob.core.windows.net
az network private-dns link vnet create -g $RG -z privatelink.blob.core.windows.net \
  -n link-vnet-pe -v vnet-pe -e false
az network private-endpoint dns-zone-group create -g $RG --endpoint-name pe-blob -n zg-blob \
  --private-dns-zone privatelink.blob.core.windows.net --zone-name blob

# Xem IP của PE và connection state
az network private-endpoint show -g $RG -n pe-blob \
  --query "{state:privateLinkServiceConnections[0].privateLinkServiceConnectionState.status, nic:networkInterfaces[0].id}" -o jsonc
```

## Bài tập Private Endpoint

### Bài PE-1. Storage + Private Endpoint + DNS

**Mục tiêu:** thấy rõ vai trò của DNS và của việc tắt public access.

**Chi phí:** 1 VM B1s, 1 PE, 1 storage, vài chục nghìn đồng. **Xoá resource group khi xong.**

**Yêu cầu:**

1. Tạo VNet `vnet-pe` (`10.50.0.0/16`) với subnet `snet-pe` (`10.50.1.0/24`) và `snet-vm` (`10.50.2.0/24`).
2. Tạo storage account với **Public network access = Disabled**.
3. Tạo 1 VM Ubuntu trong `snet-vm` (có Public IP để dùng Run command hoặc SSH).
4. **Trước khi tạo PE:** từ VM chạy `nslookup <storage>.blob.core.windows.net`. Ghi lại IP (là **IP public**) và `curl` xem mã trả về (bị chặn).
5. Tạo PE `pe-blob` cho sub-resource `blob`, **không** bật tích hợp DNS (tab DNS chọn **No**). Chạy lại `nslookup`: vẫn ra IP public. Giải thích vì sao.
6. Tạo Private DNS zone `privatelink.blob.core.windows.net`, link vào `vnet-pe`, thêm DNS zone group cho PE. Chạy lại `nslookup`: phải ra **IP private** (`10.50.1.x`).
7. Chạy `curl -s -o /dev/null -w "%{http_code} %{remote_ip}\n" https://<storage>.blob.core.windows.net/`: `remote_ip` phải là IP private của PE.
8. Từ **máy của bạn** (ngoài VNet) truy cập cùng địa chỉ: bị chặn vì public access đã tắt.
9. **Phá thử:** xoá **Virtual network link** của zone. `nslookup` lại: quay về IP public và kết nối hỏng. Thêm link lại thì hết lỗi.
10. Dọn dẹp: xoá resource group.

**Câu hỏi suy nghĩ:**

- Vì sao tạo PE xong mà chưa có DNS zone thì `nslookup` vẫn ra IP public?
- Vì sao tên public lại là CNAME trỏ tới `privatelink.*`?
- Tắt public access có đủ chặn truy cập từ Internet không, và PE có làm điều đó thay bạn không?
- Nếu cần dùng cả `blob` và `file` của cùng storage thì phải làm gì?

### Bài PE-2. Network policy: NSG và UDR trên PE

**Mục tiêu:** hiểu vì sao NSG mặc định không áp dụng cho PE và cách bật.

**Yêu cầu:**

1. Dùng hạ tầng của PE-1. Tạo NSG `nsg-pe` có rule **Deny** outbound/inbound tới IP của PE, gắn vào `snet-pe` (và NSG cho `snet-vm` nếu cần). Kiểm tra: traffic vẫn **đi được** vì network policy đang Disabled.
2. Bật **Private endpoint network policy = Network security groups** cho `snet-pe`. Kiểm tra lại: traffic bị chặn.
3. Sửa rule thành **Allow** từ `snet-vm` tới `snet-pe` cổng 443. Traffic lại thông.
4. Bật thêm **Route tables** và tạo UDR trỏ tới một NVA. Xem **Effective routes** của NIC VM, tìm route `/32` tới PE.
5. Dọn dẹp: xoá resource group.

**Câu hỏi suy nghĩ:**

- Vì sao mặc định NSG và UDR không áp dụng cho PE?
- Bật network policy ảnh hưởng đến các tài nguyên khác trong `snet-pe` thế nào?
- Muốn mọi traffic tới PE đi qua Azure Firewall ở hub thì cần bật những gì?

## Tóm tắt nhanh Private Endpoint

- **PE** = NIC có IP private trong VNet, nối tới **một tài nguyên PaaS cụ thể**, traffic đi trong **backbone Microsoft**.
- **Một PE = một sub-resource** (blob, file, sqlServer, vault...).
- **DNS là phần dễ sai nhất:** cần **Private DNS zone `privatelink.*`**, **link vào VNet**; DNS tuỳ chỉnh phải forward về **`168.63.129.16`**; on-prem cần **DNS Private Resolver** hoặc forwarder.
- Muốn thật sự private phải **tắt Public network access** trên tài nguyên đích.
- Mặc định PE **bỏ qua NSG/UDR**, bật bằng **Private endpoint network policy** trên subnet.
- PE phải **cùng region với VNet**, đích có thể khác region; truy cập được từ **VNet peering và on-prem**.
- Khác **Service Endpoint**: PE dùng **IP private**, truy cập được từ on-prem, chống exfiltration tốt, nhưng **tốn tiền** và cần DNS.
- Chi phí khoảng **$0.01/giờ** mỗi PE cộng phí dữ liệu. Lab xong phải **xoá**.
