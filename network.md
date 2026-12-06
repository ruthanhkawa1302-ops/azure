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
