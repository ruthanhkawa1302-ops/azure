# Bài tập Azure Networking

- **Phần 1 (bài 1–10):** nền tảng VNet và các dịch vụ mạng.
- **Phần 2 (bài 11–16):** external access, xem lý thuyết ở mục "Các cách truy cập từ bên ngoài" trong [network.md](network.md).

## Lưu ý về giá

- Giá là **ước tính theo USD, pay-as-you-go, region Mỹ/châu Á phổ biến** (tham khảo giữa 2025). Giá thực tế thay đổi theo region và thời điểm.
- **Hãy kiểm tra lại bằng [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)** trước khi làm.
- Cột "Làm 2 giờ" là chi phí nếu bạn tạo, thực hành khoảng 2 giờ rồi **xoá ngay**. Cột "Để quên 1 tháng" cho thấy rủi ro nếu không dọn.
- Mỗi bài tập đều có bước dọn bằng cách xoá resource group: `az group delete -n <rg> --yes --no-wait`.
- Nên đặt **Budget + alert** (Cost Management) ở mức 5–10 USD trước khi bắt đầu.

## Bảng tổng hợp

| # | Bài tập | Tài nguyên tính tiền chính | Làm 2 giờ | Để quên 1 tháng |
| --- | --- | --- | --- | --- |
| 1 | VNet và subnet | Không có | **$0** | $0 |
| 2 | NSG cho subnet | Không có (VM thử nghiệm xem bài 3) | **$0** | $0 |
| 3 | Hai VM trong cùng VNet | 2 VM B1s + 2 đĩa | **~$0.05** | ~$20 |
| 4 | VNet peering | 2 VM B1s + traffic peering | **~$0.06** | ~$21 |
| 5 | Azure Bastion (Developer SKU) | VM B1s | **~$0.03** | ~$10 |
| 6 | Load Balancer Standard | LB + Public IP + 2 VM B1s | **~$0.12** | ~$45 |
| 7 | NAT Gateway | NAT GW + Public IP + VM B1s | **~$0.15** | ~$45 |
| 8 | Private Endpoint tới Storage + Private DNS | Private Endpoint + DNS zone + Storage | **~$0.03** | ~$9 |
| 9 | VPN Gateway Site-to-Site (Basic) | VPN Gateway + Public IP | **~$0.10** | ~$31 |
| 10 | Application Gateway WAF v2 | App Gateway + Public IP + VM | **~$0.95** | ~$330 |

Tổng nếu làm cả 10 bài, mỗi bài 2 giờ và dọn sạch: khoảng **$1.5**.

---

## Bài 1. Tạo VNet và chia subnet

**Mục tiêu:** hiểu address space và subnet.

**Chi phí:** $0 (VNet, subnet miễn phí).

**Yêu cầu:**
1. Tạo VNet `vnet-lab` với address space `10.10.0.0/16` ở một region.
2. Tạo 3 subnet: `snet-web` `10.10.1.0/24`, `snet-app` `10.10.2.0/24`, `snet-db` `10.10.3.0/24`.
3. Thử tạo một subnet `/30`. Quan sát lỗi hoặc kết quả.
4. Tạo subnet `/29` và ghi lại có bao nhiêu IP dùng được (đáp án nằm trong [network.md](network.md)).
5. Thêm address space thứ hai `192.168.0.0/24` vào VNet.

**Câu hỏi:** vì sao VNet không thể trải trên nhiều region?

---

## Bài 2. Network Security Group (NSG)

**Mục tiêu:** lọc traffic theo rule và priority.

**Chi phí:** $0 (NSG miễn phí).

**Yêu cầu:**
1. Tạo `nsg-web` gắn vào `snet-web`: cho phép TCP 80 và 443 từ Internet, chặn mọi thứ khác từ Internet.
2. Tạo `nsg-db` gắn vào `snet-db`: chỉ cho phép TCP 1433 từ `snet-app`.
3. Dùng **Application Security Group** thay cho dải IP trong một rule.
4. Giải thích thứ tự ưu tiên giữa rule của bạn và các default rule (65000, 65001, 65500).

---

## Bài 3. Hai VM giao tiếp trong cùng VNet

**Mục tiêu:** kiểm tra kết nối nội bộ và vai trò của NSG.

**Chi phí:** 2 VM B1s Linux khoảng $0.0104/giờ mỗi VM, cộng đĩa. Làm 2 giờ khoảng **$0.05**.

**Yêu cầu:**
1. Tạo 2 VM Linux, một ở `snet-web`, một ở `snet-app`, **không gán public IP** cho VM thứ hai.
2. Từ VM thứ nhất, `ping` và `ssh` sang VM thứ hai bằng private IP.
3. Thêm rule NSG chặn ICMP, kiểm tra lại.
4. Dùng **Network Watcher → IP flow verify** để xem rule nào chặn.

**Dọn dẹp:** xoá resource group. Đĩa và NIC cũng tính tiền nếu để lại.

---

## Bài 4. VNet Peering

**Mục tiêu:** kết nối hai VNet khác nhau.

**Chi phí:** peering cùng region khoảng **$0.01/GB mỗi chiều**; truyền vài MB gần như $0. Cộng 2 VM B1s: khoảng **$0.06**. Peering khác region đắt hơn (khoảng $0.035–$0.09/GB).

**Yêu cầu:**
1. Tạo `vnet-a` `10.20.0.0/16` và `vnet-b` `10.30.0.0/16`, mỗi VNet một VM.
2. Thử peering khi tạo VNet thứ ba `10.20.0.0/16` (trùng dải) và ghi lại lỗi.
3. Tạo peering hai chiều giữa `vnet-a` và `vnet-b`, ping giữa hai VM.
4. Peering có **transitive** không? Tạo `vnet-c` peering với `vnet-b` rồi kiểm tra `vnet-a` → `vnet-c`.

---

## Bài 5. Truy cập VM an toàn bằng Azure Bastion

**Mục tiêu:** SSH/RDP không cần public IP.

**Chi phí:** dùng **Bastion Developer SKU** (miễn phí, có ở một số region). Bastion **Basic khoảng $0.19/giờ (~$139/tháng)** và Standard đắt hơn, **tránh dùng nếu chỉ để học**. VM B1s: tổng **~$0.03**.

**Yêu cầu:**
1. Tạo VM không có public IP.
2. Kết nối qua Bastion Developer từ Azure Portal.
3. Giải thích vì sao Bastion Basic/Standard cần subnet riêng `AzureBastionSubnet` (tối thiểu /26), còn Developer thì không.

**Dọn dẹp:** nếu lỡ tạo Bastion Basic, xoá ngay sau khi test.

---

## Bài 6. Standard Load Balancer

**Mục tiêu:** cân bằng tải cho hai web server.

**Chi phí:** Standard LB khoảng $0.025/giờ + $0.005/GB xử lý, Public IP Standard khoảng $0.005/giờ, 2 VM B1s khoảng $0.02/giờ. Làm 2 giờ khoảng **$0.12**. Để quên 1 tháng khoảng **$45**.

**Yêu cầu:**
1. Tạo 2 VM cài nginx trong một availability set hoặc khác zone.
2. Tạo Public LB, backend pool, health probe HTTP 80 và load-balancing rule.
3. Truy cập public IP nhiều lần, thấy phản hồi luân phiên giữa hai VM.
4. Tắt nginx trên một VM, quan sát health probe loại VM đó.

**Lưu ý:** Basic LB đã bị Azure ngừng hỗ trợ, nên dùng Standard.

---

## Bài 7. NAT Gateway cho outbound

**Mục tiêu:** cố định public IP khi VM đi ra Internet.

**Chi phí:** NAT Gateway khoảng $0.045/giờ + $0.045/GB, Public IP khoảng $0.005/giờ, VM B1s. Làm 2 giờ khoảng **$0.15**. Để quên 1 tháng khoảng **$45**.

**Yêu cầu:**
1. VM trong `snet-app` không có public IP, chạy `curl ifconfig.me` và ghi lại IP outbound mặc định.
2. Tạo NAT Gateway, gắn Public IP và gắn vào `snet-app`.
3. Chạy lại `curl ifconfig.me`, so sánh và đối chiếu với Public IP của NAT Gateway.

---

## Bài 8. Private Endpoint và Private DNS

**Mục tiêu:** truy cập Storage qua IP private.

**Chi phí:** Private Endpoint khoảng $0.01/giờ + $0.01/GB, Private DNS zone khoảng $0.50/tháng, Storage vài cent. Làm 2 giờ khoảng **$0.03**. Để quên 1 tháng khoảng **$9**.

**Yêu cầu:**
1. Tạo Storage account (LRS) và một VM trong VNet.
2. Tạo Private Endpoint cho dịch vụ `blob` trong `snet-db`.
3. Tạo Private DNS zone `privatelink.blob.core.windows.net` và link vào VNet.
4. Từ VM chạy `nslookup <tên-storage>.blob.core.windows.net`. Kết quả phải là IP private `10.10.3.x`.
5. Tắt public network access của Storage và kiểm tra VM vẫn truy cập được.

---

## Bài 9. VPN Gateway Site-to-Site (mô phỏng giữa hai VNet)

**Mục tiêu:** hiểu VPN Gateway và GatewaySubnet.

**Chi phí:** VPN Gateway **Basic khoảng $0.04/giờ (~$27/tháng)**, Public IP khoảng $0.005/giờ. Làm 2 giờ khoảng **$0.10**. Các SKU VpnGw1 trở lên khoảng $0.19/giờ (~$138/tháng) trở lên. Tạo gateway **mất 30–45 phút**, nhưng thời gian đó vẫn tính tiền.

**Yêu cầu:**
1. Tạo `GatewaySubnet` `/27` trong hai VNet ở hai region.
2. Tạo VPN Gateway ở mỗi bên, tạo connection kiểu **VNet-to-VNet**.
3. Ping giữa hai VM qua private IP.
4. Ghi lại: egress giữa các region tính phí theo GB.

**Dọn dẹp:** gateway nên xoá ngay sau bài tập. Giá tính theo giờ dù không có traffic.

---

## Bài 10. Application Gateway với WAF

**Mục tiêu:** Layer 7 load balancing và web application firewall.

**Chi phí:** Application Gateway WAF v2 khoảng **$0.443/giờ cố định + Capacity Units (~$0.0144/CU/giờ)**, Public IP khoảng $0.005/giờ. Làm 2 giờ khoảng **$0.95**. Để quên 1 tháng khoảng **$330**, đây là bài **đắt nhất**, hãy dọn ngay.

**Yêu cầu:**
1. Tạo subnet `snet-agw` `/24` riêng cho Application Gateway.
2. Tạo Application Gateway WAF v2 với backend là VM nginx.
3. Thêm path-based routing: `/images/*` và `/api/*` đến hai backend pool khác nhau.
4. Bật WAF ở chế độ **Prevention** với OWASP, thử gửi `?id=1' OR '1'='1` và kiểm tra bị chặn (HTTP 403).
5. So sánh với Load Balancer ở bài 6: khi nào chọn cái nào?

---

# Phần 2. External access

Phần 1 đã có các cách: Bastion (bài 5), Load Balancer (bài 6), NAT Gateway (bài 7), VPN Site-to-Site (bài 9), Application Gateway (bài 10). Phần này bổ sung các cách còn lại.

| # | Bài tập | Chiều traffic | Tài nguyên tính tiền chính | Làm 2 giờ | Để quên 1 tháng |
| --- | --- | --- | --- | --- | --- |
| 11 | Public IP trên VM + NSG giới hạn IP | Inbound | VM B1s + Public IP | **~$0.03** | ~$12 |
| 12 | Default outbound và private subnet | Outbound | VM B1s | **~$0.03** | ~$10 |
| 13 | Azure Firewall Basic: DNAT và lọc outbound | Inbound + Outbound | Firewall Basic + 2 Public IP + VM | **~$0.85** | ~$300 |
| 14 | Azure Front Door Standard | Inbound (global) | Front Door base fee + VM | **~$0.12** | ~$45 |
| 15 | Traffic Manager giữa hai region | Inbound (DNS) | 2 App Service F1 (free) + health check | **~$0** | ~$1 |
| 16 | VPN Point-to-Site | Hybrid | VPN Gateway Basic + Public IP | **~$0.10** | ~$31 |

Tổng phần 2 nếu làm mỗi bài 2 giờ và dọn sạch: khoảng **$1.2**. Bài 13 chiếm phần lớn chi phí.

---

## Bài 11. Public IP trên VM và giới hạn bằng NSG

**Mục tiêu:** hiểu cách đơn giản nhất để mở VM ra Internet và rủi ro đi kèm.

**Chi phí:** VM B1s khoảng $0.0104/giờ, Public IP Standard khoảng $0.005/giờ. Làm 2 giờ khoảng **$0.03**.

**Yêu cầu:**
1. Tạo VM Linux có Public IP Standard, cài nginx.
2. Thử truy cập `http://<public-ip>`. Quan sát: Public IP Standard **mặc định chặn inbound** cho đến khi NSG cho phép.
3. Tạo rule NSG cho phép TCP 80 từ mọi nơi, và TCP 22 **chỉ từ IP của bạn** (xem bằng `curl ifconfig.me`).
4. Sau 30 phút, vào **Network Watcher → NSG flow logs** hoặc xem `/var/log/auth.log` trên VM: có bao nhiêu lần dò SSH từ IP lạ?
5. Gỡ Public IP khỏi NIC, chuyển sang truy cập qua Bastion (bài 5).

**Câu hỏi:** vì sao không nên mở cổng 22/3389 ra `0.0.0.0/0`?

---

## Bài 12. Default outbound access và private subnet

**Mục tiêu:** hiểu VM đi ra Internet bằng IP nào khi không cấu hình gì.

**Chi phí:** VM B1s. Làm 2 giờ khoảng **$0.03**.

**Yêu cầu:**
1. Tạo subnet `snet-public` bình thường và subnet `snet-private` với tuỳ chọn **Private subnet** (`--default-outbound false`).
2. Tạo VM không có Public IP trong mỗi subnet.
3. Trên mỗi VM chạy `curl -m 10 ifconfig.me`. VM ở subnet private phải **không ra được Internet**.
4. Khởi động lại VM ở `snet-public` (Stop/Deallocate rồi Start), chạy lại lệnh: IP outbound có thay đổi không?
5. Gắn NAT Gateway (bài 7) vào `snet-private` và kiểm tra lại.

**Lưu ý:** VNet mới có thể đã mặc định là private subnet tuỳ phiên bản API. Ghi lại hành vi bạn thấy.

---

## Bài 13. Azure Firewall Basic: DNAT và lọc outbound

**Mục tiêu:** dùng firewall làm cửa vào và cửa ra tập trung.

**Chi phí:** Azure Firewall **Basic khoảng $0.395/giờ + $0.065/GB**, 2 Public IP (firewall và management) khoảng $0.01/giờ, VM B1s. Làm 2 giờ khoảng **$0.85**. Để quên 1 tháng khoảng **$300**. Firewall Standard khoảng $1.25/giờ (~$900/tháng), **không dùng cho lab**.

**Yêu cầu:**
1. Tạo `AzureFirewallSubnet` `/26` và `AzureFirewallManagementSubnet` `/26` (Basic SKU bắt buộc).
2. Tạo Azure Firewall Basic kèm Firewall Policy.
3. Tạo VM nginx không có Public IP trong `snet-web`.
4. **Inbound:** thêm DNAT rule `<firewall-public-ip>:8080 → <vm-private-ip>:80`, truy cập thử từ trình duyệt.
5. **Outbound:** tạo route table với route `0.0.0.0/0 → <firewall-private-ip>` gắn vào `snet-web`. Thêm application rule chỉ cho phép `*.ubuntu.com`.
6. Trên VM: `sudo apt update` (thành công) và `curl https://www.google.com` (bị chặn).
7. Xem log trong **Firewall → Logs**.

**Dọn dẹp:** xoá ngay khi xong. Firewall tính tiền theo giờ dù không có traffic.

---

## Bài 14. Azure Front Door Standard

**Mục tiêu:** điểm vào toàn cầu cho web app.

**Chi phí:** Front Door Standard có **base fee khoảng $35/tháng** (tính theo giờ, khoảng $0.048/giờ) + phí request và dữ liệu (lab gần như $0), VM B1s + Public IP. Làm 2 giờ khoảng **$0.12**. Bản Premium có base fee khoảng $330/tháng, **không dùng cho lab**.

**Yêu cầu:**
1. Dùng VM nginx của bài 11 làm origin, hoặc tạo App Service F1 (miễn phí).
2. Tạo Front Door profile Standard, endpoint, origin group với health probe.
3. Truy cập qua `https://<endpoint>.azurefd.net`. Kiểm tra header phản hồi `x-azure-ref`.
4. Giới hạn NSG của VM chỉ nhận traffic từ service tag **AzureFrontDoor.Backend**, rồi thử truy cập trực tiếp vào Public IP của VM (phải bị chặn).
5. Thêm một origin thứ hai ở region khác, tắt origin đầu tiên và quan sát failover.

---

## Bài 15. Traffic Manager giữa hai region

**Mục tiêu:** phân phối người dùng bằng DNS.

**Chi phí:** Traffic Manager khoảng $0.54/triệu truy vấn DNS + khoảng $0.36/endpoint/tháng cho health check. Dùng 2 App Service **F1 (miễn phí)**. Làm 2 giờ khoảng **$0**.

**Yêu cầu:**
1. Tạo 2 App Service F1 ở 2 region, mỗi app hiển thị tên region của nó.
2. Tạo Traffic Manager profile kiểu **Priority**, thêm 2 endpoint.
3. Chạy `nslookup <tên>.trafficmanager.net` để xem CNAME trỏ về app nào.
4. Dừng app ưu tiên 1, đợi health check, chạy lại `nslookup` (lưu ý TTL).
5. Đổi sang kiểu **Performance** và **Weighted**, so sánh kết quả.

**Câu hỏi:** vì sao Traffic Manager không thấy traffic HTTP thật, khác với Front Door?

---

## Bài 16. VPN Point-to-Site

**Mục tiêu:** máy cá nhân kết nối vào VNet bằng IP private.

**Chi phí:** VPN Gateway **Basic khoảng $0.04/giờ**, Public IP khoảng $0.005/giờ. Làm 2 giờ khoảng **$0.10** (tạo gateway mất 30–45 phút, vẫn tính tiền). VpnGw1 khoảng $0.19/giờ (~$138/tháng).

**Yêu cầu:**
1. Tạo `GatewaySubnet` `/27` và VPN Gateway Basic. Basic SKU **chỉ tạo được bằng CLI/PowerShell** và chỉ hỗ trợ **SSTP với chứng chỉ** cho P2S.
2. Tạo root certificate và client certificate tự ký trên Windows bằng PowerShell (`New-SelfSignedCertificate`).
3. Cấu hình P2S: address pool `172.16.201.0/24`, upload public key của root certificate.
4. Tải VPN client, kết nối từ máy Windows của bạn.
5. Chạy `ssh` vào VM bằng **private IP**, VM không có Public IP.
6. Nếu muốn dùng OpenVPN hoặc Entra ID authentication thì cần VpnGw1 trở lên. Ghi lại chênh lệch giá.

**Dọn dẹp:** xoá gateway ngay khi xong; xoá cả certificate trong `Cert:\CurrentUser\My` nếu không dùng nữa.

---

## Quy trình an toàn cho mỗi bài

1. `az account show` để chắc chắn đúng subscription.
2. Tạo mọi thứ trong **một resource group riêng** cho bài đó, tên dạng `rg-lab-bai01`.
3. Với bài dùng Bicep/Terraform, chạy `what-if` hoặc `plan` trước.
4. Xong bài, xoá resource group và kiểm tra lại trong Cost Management sau 24 giờ.

## Thứ tự gợi ý

Bài 1 → 2 → 3 → 4 → 5 (nền tảng, gần như miễn phí) → 6 → 7 → 8 (có phí nhỏ) → 9 → 10 (đắt nhất).

Phần 2: Bài 11 → 12 → 15 (gần như miễn phí) → 14 → 16 → 13 (đắt nhất, làm cuối).
