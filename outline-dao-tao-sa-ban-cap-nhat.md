# Outline đào tạo SA

> Trạng thái: Đây là khung outline ban đầu. Nội dung chi tiết cho từng mục sẽ được bổ sung sau khi có thông tin nguồn.

## 1. Tổng quan

### 1.1. Hiểu về NetNam

NetNam là Công ty Cổ phần NetNam, một trong những ISP tiên phong tại Việt Nam từ năm 1994. NetNam định vị mình là đối tác cung cấp dịch vụ Internet và quản trị công nghệ thông tin toàn diện cho doanh nghiệp, tổ chức trong và ngoài nước.

Điểm cốt lõi trong cách NetNam cung cấp dịch vụ là lấy khách hàng làm trọng tâm, thiết kế giải pháp theo nhu cầu thực tế, hỗ trợ vận hành 24/7/365 và đảm bảo dịch vụ ổn định, an toàn, bảo mật. Với Sales Admin, cần hiểu NetNam không chỉ bán một đường truyền hay một thiết bị riêng lẻ, mà thường cung cấp một gói dịch vụ gồm kết nối, hạ tầng, vận hành, hỗ trợ kỹ thuật, bảo mật và các thủ tục triển khai đi kèm.

NetNam có kinh nghiệm lâu năm trong lĩnh vực Internet và CNTT, có trụ sở/chi nhánh tại Hà Nội, TP. Hồ Chí Minh, Đà Nẵng, cùng các điểm kết nối quốc tế như Singapore và Hồng Kông. Hạ tầng này giúp NetNam cung cấp dịch vụ kết nối ổn định cho các khách hàng doanh nghiệp, khách sạn, sự kiện, tổ chức và tập đoàn đa quốc gia.

### 1.2. NetNam đang cung cấp những nhóm dịch vụ gì?

NetNam cung cấp nhiều nhóm dịch vụ CNTT/viễn thông cho khách hàng doanh nghiệp. Với Sales Admin, không cần học thuộc từng dịch vụ theo hướng kỹ thuật sâu, mà cần nhận diện được dịch vụ thuộc nhóm nào, liên quan đến loại hồ sơ nào và khi xử lý hợp đồng/BOM/task cần chú ý thông tin gì.

#### 1.2.1. Dịch vụ kết nối

Đây là nhóm dịch vụ nền tảng, phục vụ nhu cầu kết nối Internet, truyền dữ liệu, kết nối giữa các điểm/site và kết nối lên nền tảng đám mây.

Các dịch vụ gồm:

- Kênh truyền Internet riêng biệt (Premium DIA).
- Giải pháp dự phòng sử dụng 5G2B & LEO.
- Dịch vụ truyền số liệu.
- SD-WAN.
- Kết nối đám mây.
- Giám sát lưu lượng hệ thống mạng.

Với Sales Admin, nhóm dịch vụ này thường liên quan trực tiếp đến: băng thông, địa điểm triển khai, IP, thuê kênh, backup link, vị trí bàn giao, thời gian triển khai, BOM, hợp đồng và phối hợp với ISP/đối tác hạ tầng.

##### Minh họa nhanh nhóm dịch vụ Connectivity cốt lõi của NetNam

Connectivity là nhóm dịch vụ nền tảng của NetNam. Có thể hiểu đây là lớp "đường kết nối" giúp khách hàng đi Internet, kết nối giữa các văn phòng/chi nhánh, kết nối về hệ thống trung tâm dữ liệu hoặc kết nối lên cloud. Nhiều dịch vụ khác như quản trị hạ tầng, bảo mật, giám sát hoặc cloud thường vẫn cần một lớp kết nối ổn định bên dưới.

Một số mô hình thường gặp:

- Internet doanh nghiệp đa upstream trong nước/quốc tế:
  ![Internet đa upstream trong nước và quốc tế](vi-du-dich-vu/internet-da-upstream-trong-nuoc-quoc-te.png)

- MPLS/kênh truyền số liệu giữa 2 điểm khách hàng qua NetNam Core:
  ![MPLS 2 điểm khách hàng qua NetNam Core](vi-du-dich-vu/mpls-2-diem-kh-netnam-core.png)

- MPLS liên vùng Hà Nội - Hồ Chí Minh qua 2 core NetNam:
  ![MPLS Hà Nội Hồ Chí Minh qua 2 core NetNam](vi-du-dich-vu/mpls-ha-noi-hcm-2-core-netnam.png)

- Cloud Connect từ Hồ Chí Minh đi Singapore qua NetNam Core:
  ![Cloud Connect HCM Singapore qua NetNam Core](vi-du-dich-vu/cloud-connect-hcm-singapore-netnam-core.png)

Với Sales Admin, khi gặp nhóm dịch vụ Connectivity cần kiểm tra tối thiểu:

- Dịch vụ là Internet/DIA, MPLS/truyền số liệu, SD-WAN hay Cloud Connect?
- Có bao nhiêu điểm kết nối và địa chỉ từng điểm là gì?
- Băng thông mỗi điểm là bao nhiêu?
- Có yêu cầu IP public tĩnh, routing, VLAN hoặc cổng bàn giao không?
- Site thuộc ONNET hay OFFNET?
- Có cần thuê kênh từ ISP/đối tác không?
- Có backup link hoặc tuyến dự phòng không?
- Điểm bàn giao dịch vụ nằm tại đâu: rack khách hàng, phòng server, tầng kỹ thuật, cổng tòa nhà hay data center?
- BOM/hợp đồng/phụ lục/task triển khai đã thể hiện đúng băng thông, địa điểm, thời hạn dịch vụ, chi phí thuê kênh và phạm vi bàn giao chưa?

#### 1.2.2. Dịch vụ Quản trị Hạ tầng Hệ thống CNTT toàn diện

Đây là nhóm dịch vụ giúp khách hàng vận hành, giám sát, bảo trì và quản trị hệ thống CNTT. Mục tiêu là giúp khách hàng giảm tải cho đội ngũ IT nội bộ, đảm bảo hệ thống hoạt động ổn định và có đầu mối hỗ trợ khi phát sinh sự cố.

Các dịch vụ gồm:

- Quản lý hạ tầng CNTT.
- Bảo trì hệ thống CNTT.
- Giám sát hạ tầng & ứng dụng.
- Quản trị SD-WAN.
- Quản trị hệ thống Email doanh nghiệp.
- Quản lý truy cập Internet (HSIA).
- NetCloudX.
- Hỗ trợ kỹ thuật trực tiếp/từ xa.
- Hỗ trợ CNTT tại chỗ.

Với Sales Admin, nhóm dịch vụ này thường cần chú ý: phạm vi quản trị, thiết bị/hệ thống nằm trong phạm vi, hình thức hỗ trợ, thời gian hỗ trợ, SLA, báo cáo định kỳ, đầu mối phối hợp và nội dung cần đưa vào hợp đồng/phụ lục/SOW.

#### 1.2.3. Dịch vụ An ninh mạng

Đây là nhóm dịch vụ giúp khách hàng giám sát, đánh giá, kiểm thử và tăng cường an toàn thông tin cho hệ thống.

Các dịch vụ gồm:

- NetGuardX - Giám sát An ninh mạng 24/7.
- Tư vấn tuân thủ pháp lý.
- Đánh giá rủi ro bảo mật.
- Kiểm thử bảo mật.

Với Sales Admin, nhóm dịch vụ này thường cần chú ý: tên dịch vụ, phạm vi giám sát/đánh giá, hệ thống nằm trong phạm vi, loại báo cáo, thời gian hỗ trợ, trách nhiệm phối hợp giữa NetNam và khách hàng, cũng như các yêu cầu bảo mật thông tin trong hồ sơ.

#### 1.2.4. Dịch vụ Công nghệ Sự kiện

Đây là nhóm dịch vụ phục vụ các sự kiện, hội nghị, chương trình của khách hàng, đặc biệt khi khách hàng cần kết nối Internet/Wi-Fi và các công nghệ hỗ trợ trải nghiệm người tham dự.

Các dịch vụ gồm:

- Internet & Wi-Fi.
- Wifi CX.
- AR-VR.
- Livestreaming.
- Photobooth.
- Web ticket.
- Voting.
- QR Check-In.
- Photo AI Search.

Với Sales Admin, nhóm dịch vụ này thường cần chú ý: thời gian sự kiện, địa điểm, số lượng người tham dự, yêu cầu Internet/Wi-Fi, thiết bị cần chuẩn bị, nhân sự onsite, mốc setup/chạy thử/vận hành/nghiệm thu và các hạng mục nhỏ cần thể hiện rõ trong báo giá hoặc hợp đồng.

#### 1.2.5. Các dịch vụ khác

Ngoài các nhóm dịch vụ chính, NetNam còn cung cấp một số dịch vụ phục vụ khách sạn, tòa nhà hoặc trải nghiệm người dùng cuối.

Các dịch vụ gồm:

- IPTV.
- TV Casting.

Với Sales Admin, nhóm dịch vụ này cần chú ý: số lượng phòng/thiết bị, phạm vi tích hợp, yêu cầu tùy chỉnh, thiết bị do bên nào cung cấp, điều kiện triển khai tại địa điểm khách hàng và phạm vi hỗ trợ sau triển khai.

### 1.3. Sales Admin cần nhìn dịch vụ NetNam theo cách nào?

Đối với Sales Admin, mục tiêu không phải là hiểu sâu như kỹ thuật triển khai, mà là hiểu đủ để đọc đúng hồ sơ, điền đúng thông tin, phối hợp đúng phòng ban và kiểm tra đúng các điểm quan trọng trong quá trình từ bán hàng đến triển khai.

Khi nhìn một dịch vụ NetNam, Sales Admin nên xác định được:

- Dịch vụ thuộc nhóm nào: kết nối, quản trị hạ tầng, cloud, an ninh mạng, công nghệ sự kiện hay dịch vụ khác.
- Khách hàng mua dịch vụ để giải quyết nhu cầu gì.
- NetNam cam kết cung cấp đầu ra gì cho khách hàng.
- Dịch vụ có liên quan đến băng thông, IP, thiết bị, thuê kênh, nhân sự hỗ trợ, SLA hoặc địa điểm triển khai hay không.
- Thông tin nào cần đưa vào hợp đồng, phụ lục, bảng giá, SOW, BOM hoặc task triển khai.
- Phần nào cần phối hợp với Sales, Techsales, kỹ thuật, ISP/đối tác hoặc khách hàng.

Nói ngắn gọn: Sales Admin cần hiểu dịch vụ ở mức đủ để quản lý hồ sơ và điều phối công việc chính xác, tránh sai thông tin trong hợp đồng/bảng giá, bỏ sót chi phí trong BOM, hiểu nhầm yêu cầu thuê kênh hoặc thiếu dữ liệu khi chuyển sang triển khai.

### 1.4. Cách nhớ nhanh các dịch vụ NetNam bằng case đời thường

Để dễ nhớ, Sales Admin có thể hình dung dịch vụ NetNam theo các tình huống quen thuộc thay vì học thuộc từng tên dịch vụ riêng lẻ. Mỗi tình huống dưới đây tương ứng với một nhóm dịch vụ trong danh mục NetNam vừa cập nhật.

#### Case 1: Khách hàng cần "đường Internet riêng, ổn định, có cam kết"

Nhóm dịch vụ liên quan:

- Kênh truyền Internet riêng biệt (Premium DIA).
- Giải pháp dự phòng sử dụng 5G2B & LEO.
- Giám sát lưu lượng hệ thống mạng.

Cách nhớ đời thường:

> Khách hàng cần một "làn đường riêng" để đi Internet, không muốn dùng chung kiểu phổ thông, cần ổn định, có thông số rõ ràng và có người chịu trách nhiệm khi sự cố.

Sales Admin cần chú ý:

- Băng thông bao nhiêu?
- Có yêu cầu IP tĩnh/IP public không?
- Địa điểm triển khai ở đâu?
- Site này ONNET hay OFFNET?
- Có cần backup bằng 5G2B/LEO không?
- Có cần giám sát lưu lượng không?
- SLA/thời gian xử lý sự cố ghi thế nào trong hợp đồng?

#### Case 2: Khách hàng có nhiều chi nhánh hoặc cần kết nối dữ liệu giữa các điểm

Nhóm dịch vụ liên quan:

- Dịch vụ truyền số liệu.
- SD-WAN.
- Kết nối đám mây.

Cách nhớ đời thường:

> Khách hàng có nhiều "nhà", nhiều văn phòng, nhà máy hoặc hệ thống trên cloud, cần nối các điểm này lại với nhau để dữ liệu đi qua lại ổn định, an toàn và dễ quản lý.

Sales Admin cần chú ý:

- Có bao nhiêu điểm cần kết nối?
- Điểm đầu/điểm cuối là đâu?
- Băng thông mỗi điểm bao nhiêu?
- Kết nối là point-to-point, nhiều điểm, SD-WAN hay kết nối lên cloud?
- Có cần backup không?
- Thiết bị tại mỗi site do ai cung cấp/quản lý?
- Có yêu cầu đặc biệt về thời gian triển khai hoặc nghiệm thu không?

#### Case 3: Khách hàng không muốn tự vận hành toàn bộ hệ thống IT

Nhóm dịch vụ liên quan:

- Quản lý hạ tầng CNTT.
- Bảo trì hệ thống CNTT.
- Giám sát hạ tầng & ứng dụng.
- Quản trị SD-WAN.
- Quản trị hệ thống Email doanh nghiệp.
- Quản lý truy cập Internet (HSIA).
- NetCloudX.
- Hỗ trợ kỹ thuật trực tiếp/từ xa.
- Hỗ trợ CNTT tại chỗ.

Cách nhớ đời thường:

> Khách hàng muốn có một "đội IT thuê ngoài" để theo dõi, bảo trì, xử lý sự cố, hỗ trợ người dùng và quản trị các hệ thống quan trọng khi cần.

Sales Admin cần chú ý:

- NetNam hỗ trợ từ xa, trực tiếp hay onsite?
- Hỗ trợ theo giờ hành chính hay 24/7?
- SLA phản hồi/xử lý là bao lâu?
- Phạm vi hỗ trợ gồm hạ tầng, mạng, SD-WAN, email, Internet/HSIA, cloud hay người dùng cuối?
- Có báo cáo định kỳ không?
- Có nhân sự onsite không?
- SOW đã mô tả rõ NetNam làm gì và khách hàng phối hợp gì chưa?

#### Case 4: Khách hàng lo về an ninh mạng, rủi ro bảo mật hoặc tuân thủ

Nhóm dịch vụ liên quan:

- NetGuardX - Giám sát An ninh mạng 24/7.
- Tư vấn tuân thủ pháp lý.
- Đánh giá rủi ro bảo mật.
- Kiểm thử bảo mật.

Cách nhớ đời thường:

> Khách hàng cần một "đội bảo vệ số" để theo dõi hệ thống, phát hiện rủi ro, kiểm thử điểm yếu và hỗ trợ đáp ứng yêu cầu tuân thủ.

Sales Admin cần chú ý:

- Dịch vụ là giám sát 24/7, tư vấn tuân thủ, đánh giá rủi ro hay kiểm thử bảo mật?
- Phạm vi gồm hệ thống nào?
- Có báo cáo kết quả không?
- Có cam kết thời gian cảnh báo/ứng phó không?
- Có yêu cầu tuân thủ pháp lý hoặc tiêu chuẩn nào không?
- Có thông tin nhạy cảm cần bảo mật trong hồ sơ không?

#### Case 5: Khách hàng tổ chức sự kiện cần Internet, Wi-Fi và công nghệ hỗ trợ

Nhóm dịch vụ liên quan:

- Internet & Wi-Fi.
- Wifi CX.
- AR-VR.
- Livestreaming.
- Photobooth.
- Web ticket.
- Voting.
- QR Check-In.
- Photo AI Search.

Cách nhớ đời thường:

> Khách hàng tổ chức một sự kiện và cần NetNam lo phần "kết nối + trải nghiệm công nghệ" để khách tham dự dùng Wi-Fi, check-in, xem livestream, bình chọn, tương tác hoặc tra cứu hình ảnh.

Sales Admin cần chú ý:

- Sự kiện diễn ra ở đâu, ngày nào, trong bao lâu?
- Dự kiến bao nhiêu người tham dự?
- Cần Internet/Wi-Fi hay thêm các dịch vụ event tech khác?
- Có cần nhân sự trực onsite không?
- Có thiết bị, đường truyền, vật tư nào cần chuẩn bị?
- Mốc setup, chạy thử, vận hành và nghiệm thu là khi nào?
- Báo giá/hợp đồng đã tách rõ từng hạng mục dịch vụ chưa?

#### Case 6: Khách sạn, tòa nhà hoặc địa điểm dịch vụ cần nâng trải nghiệm người dùng cuối

Nhóm dịch vụ liên quan:

- IPTV.
- TV Casting.

Cách nhớ đời thường:

> Khách hàng muốn nâng trải nghiệm giải trí và hiển thị nội dung cho người dùng cuối, ví dụ khách lưu trú trong khách sạn có thể xem IPTV hoặc casting nội dung từ thiết bị cá nhân lên TV.

Sales Admin cần chú ý:

- Khách hàng cần IPTV, TV Casting hay cả hai?
- Có bao nhiêu phòng/TV/thiết bị?
- Thiết bị do NetNam, khách hàng hay bên thứ ba cung cấp?
- Có yêu cầu tích hợp với hệ thống hiện có không?
- Có yêu cầu tùy chỉnh giao diện/nội dung không?
- Phạm vi bảo trì/hỗ trợ sau triển khai là gì?

#### Cách nhớ tổng quát

Có thể nhớ nhanh bằng câu:

> "NetNam giúp khách hàng kết nối, vận hành, bảo vệ và triển khai công nghệ cho sự kiện/trải nghiệm người dùng."

Tương ứng:

- **Kết nối**: Premium DIA, truyền số liệu, SD-WAN, kết nối đám mây, backup 5G2B & LEO, giám sát lưu lượng.
- **Vận hành**: quản lý hạ tầng CNTT, bảo trì, giám sát hạ tầng & ứng dụng, quản trị SD-WAN, email, HSIA, NetCloudX, hỗ trợ trực tiếp/từ xa, hỗ trợ CNTT tại chỗ.
- **Bảo vệ**: NetGuardX, tư vấn tuân thủ pháp lý, đánh giá rủi ro bảo mật, kiểm thử bảo mật.
- **Sự kiện**: Internet & Wi-Fi, Wifi CX, AR-VR, Livestreaming, Photobooth, Web ticket, Voting, QR Check-In, Photo AI Search.
- **Trải nghiệm**: IPTV, TV Casting.

Với Sales Admin, khi gặp một dịch vụ chưa quen, có thể tự hỏi 5 câu:

1. Dịch vụ này thuộc nhóm nào?
2. Khách hàng dùng nó để giải quyết vấn đề gì?
3. NetNam phải bàn giao điều gì?
4. Có thông số nào cần đưa vào hợp đồng/bảng giá/BOM/task không?
5. Có cần phối hợp với Sales, Techsales, kỹ thuật, ISP, đối tác hay khách hàng không?

## 2. Chi tiết về công việc của SA

### 2.1. Hợp đồng

#### 2.1.1. Check BOM và dự toán kinh doanh

- Mục đích của việc check BOM.
- BOM liên quan chủ yếu đến phần giá và cấu phần chi phí.
- Các nội dung SA cần hiểu khi đọc BOM:
  - Thiết bị.
  - Vật tư.
  - Nhân công.
  - Phí thuê kênh.
  - Chi phí triển khai.
  - Chi phí vận hành/quản trị nếu có.
  - Các loại chi phí khác trong BOM của Techsales.
- Cách liên kết thông tin trong BOM với yêu cầu dịch vụ của khách hàng.
- Các điểm cần kiểm tra trước khi chuyển sang bước tiếp theo.

#### 2.1.2. Soạn hợp đồng

- Mục đích của việc nắm thông tin dịch vụ khi soạn hợp đồng.
- Các thông tin cơ bản cần biết để điền bảng giá:
  - Dịch vụ là gì?
  - NetNam làm gì cho khách hàng?
  - Khách hàng nhận được kết quả/đầu ra nào?
  - Thông số cơ bản của dịch vụ.
  - Điều kiện, phạm vi, giới hạn dịch vụ nếu có.
- Các ví dụ dịch vụ cần nắm:
  - DIA: băng thông, IP, cam kết, mô hình bàn giao.
  - MISP: mục đích dịch vụ, cách NetNam tham gia vận hành/quản trị.
  - SOW: phạm vi công việc, hạng mục NetNam thực hiện, hạng mục khách hàng phối hợp.
  - Thiết bị quản trị: loại thiết bị, vai trò, phạm vi quản trị.
- Các lỗi thường gặp khi soạn hợp đồng do chưa hiểu dịch vụ.

### 2.2. Thuê kênh

#### 2.2.1. Hiểu về thuê kênh

- Thuê kênh là gì?
Việc thuê kênh xuất phát từ việc có những khu vực NetNam **không chủ động được về mặt hạ tầng vật lý (không tự kéo cáp được)**, gọi là khu vực OFFNET. Khi đó, NetNam phải thuê lại hạ tầng truyền dẫn của các nhà mạng đối tác (3rd ISP như VNPT, Viettel, CMC) để kết nối kênh truyền cho khách hàng
- Khi nào NetNam phải thuê kênh từ ISP/đối tác? Tại những khu vực mà NetNam không có cáp/hết cáp, khu vực độc quyền hạ tầng (VSIP, QTSC, ACT).
- Vai trò của kênh thuê trong phương án dịch vụ tổng thể : cung cấp cho Sales nhiều phương án dự toán để Sales có cơ sở báo giá phù hợp đến Khách hàng.

#### 2.2.2. Đọc hiểu yêu cầu trên task của Techsales

Task thuê kênh của Techsales/TSL là đầu vào để SA đi khảo sát giá, khả năng đáp ứng và phương án thuê kênh từ ISP/đối tác. Khi đọc task, SA không cần tự thiết kế phương án kỹ thuật, nhưng cần hiểu đủ để gửi đúng yêu cầu cho ISP, nhận đúng phản hồi và báo lại đúng thông tin cho Sales/TSL.

##### 2.2.2.1. Mục tiêu của task thuê kênh

Task thuê kênh thường có 3 mục tiêu chính:

- Khảo sát xem ISP/đối tác có hạ tầng tại địa điểm khách hàng hay không.
- Lấy báo giá/chi phí thuê kênh để Sales có cơ sở tính phương án kinh doanh.
- Xác nhận các điều kiện kỹ thuật và điều kiện bàn giao để TSL/triển khai đánh giá phương án.

Ghi chú: Việc xác định loại kênh cần thuê sẽ do TSL chỉ định trong task để phù hợp với phương án kỹ thuật. SA có trách nhiệm phối hợp/trao đổi với ISP để đáp ứng các tiêu chí kỹ thuật đề ra. Các tiêu chí kỹ thuật quan trọng nên được xác nhận qua email hoặc kênh trao đổi có thể lưu lại.

##### 2.2.2.2. Cách đọc nhanh một task thuê kênh

Khi nhận task, SA nên đọc theo thứ tự sau:

1. **Khách hàng và đầu mối**
   - Tên khách hàng là gì?
   - Ai là người liên hệ tại khách hàng?
   - AM/Sales phụ trách là ai?

2. **Địa điểm cần khảo sát**
   - Địa chỉ triển khai ở đâu?
   - Với kênh truyền số liệu/MPLS, đâu là điểm đầu và điểm cuối?
   - Địa điểm có nằm trong khu công nghiệp, tòa nhà, khu vực độc quyền hạ tầng hoặc vị trí khó kéo cáp không?

3. **Loại kênh cần thuê**
   - Internet FTTx/ILL hay MPLS/Layer 2/Layer 3?
   - Có yêu cầu AON/GPON không?
   - Có cần IP public tĩnh không?

4. **Thông số dịch vụ**
   - Băng thông tối thiểu bao nhiêu?
   - Số lượng kênh cần thuê?
   - Có yêu cầu thiết bị bàn giao là modem, converter hay SFP không?

5. **Tiêu chí kỹ thuật và lưu ý đặc biệt**
   - Có ưu tiên ISP nào không?
   - Có yêu cầu kỹ thuật đặc biệt như MTU, Q-in-Q, VLAN transparency, BERT/RFC2544 test không?
   - Có deadline khảo sát/báo giá/triển khai không?

##### 2.2.2.3. Mẫu task thuê kênh Internet

Ví dụ nội dung một task thuê kênh Internet:

```text
Dear SA,

Nhờ Admin hỗ trợ khảo sát thuê kênh đối tác theo nội dung sau:

- Tên Khách hàng:
- Liên hệ:
- AM phụ trách:
        - Loại kênh: FTTx/ILL
        - Địa chỉ:
        - Số lượng:
        - Gói cước: tối thiểu [ ] IPv4 Public tĩnh
        - Băng thông: tối thiểu [ ] Mbps
        - Thiết bị dự kiến lắp đặt là gì? Modem/Converter hay SFP
        - Hạ tầng AON/GPON

Ưu tiên ISP:
Lưu ý khác:

Cần thêm thông tin nhờ SA báo lại giúp TSL nhé
Cảm ơn SA
```

SA cần chú ý:

- Với FTTx/ILL, cần làm rõ có IP public tĩnh hay không.
- Nếu task yêu cầu băng thông tối thiểu, SA cần hỏi ISP theo đúng mức tối thiểu đó.
- Nếu ISP chỉ cung cấp GPON, cần ghi nhận có thiết bị GPON ONT/Router của ISP hay không.
- Nếu khách hàng yêu cầu dịch vụ ổn định/cam kết cao, cần báo lại Sales/TSL nếu ISP chỉ đáp ứng gói phổ thông hoặc không cam kết băng thông.

##### 2.2.2.4. Mẫu task thuê kênh MPLS

Ví dụ nội dung một task thuê kênh MPLS:

```text
Dear SA,

Nhờ Admin hỗ trợ khảo sát thuê kênh đối tác theo nội dung sau:

- Tên Khách hàng:
- Liên hệ:
- AM phụ trách:
        - Loại kênh: MPLS Layer 2 Mbps
        - Điểm đầu:
        - Địa cuối: 10A Nguyễn Thị Minh Khai, P.Sài Gòn, TPHCM
        - Số lượng: 1
        - Thiết bị dự kiến lắp đặt là gì? Modem/Converter hay SFP
        - Hạ tầng AON/GPON

Ưu tiên ISP:
Lưu ý khác: kênh MPLS Layer 2 cần phải đáp ứng các tiêu chí kỹ thuật sau
     Hỗ trợ MTU: thấp nhất 9000
     Hỗ trợ Q-in-Q (tên gọi khác VLAN transparency)
     Hỗ trợ Layer 2 protocol tunneling for CDP, LACP, LLDP, RPVST and STP
     Pass End-to-End BERT và RFC2544 test (NetNam tự test khi nghiệm thu)

Cần thêm thông tin nhờ SA báo lại giúp TSL nhé
Cảm ơn SA
```

SA cần chú ý:

- Với MPLS/Layer 2, điểm đầu và điểm cuối phải chính xác.
- Các tiêu chí kỹ thuật trong phần "Lưu ý khác" không nên bỏ qua khi gửi ISP.
- Nếu ISP không xác nhận được MTU, Q-in-Q, Layer 2 protocol tunneling hoặc test BERT/RFC2544, SA cần báo lại TSL để đánh giá rủi ro.
- Không tự diễn giải lại tiêu chí kỹ thuật theo cách đơn giản hóa quá mức; nên giữ nguyên yêu cầu của TSL khi gửi ISP.

##### 2.2.2.5. Cách hiểu phản hồi từ ISP

Khi ISP phản hồi, SA nên tách nội dung theo các nhóm sau:

- **Có hạ tầng/có thể cung cấp**: ISP xác nhận có khả năng triển khai tại địa điểm khách hàng.
- **Cần khảo sát thêm**: ISP chưa thể báo giá/kết luận ngay, cần khảo sát thực địa hoặc kiểm tra hạ tầng.
- **Không có hạ tầng/hết cáp/không đáp ứng**: cần báo lại Sales/TSL để chọn ISP khác hoặc phương án khác.
- **Có điều kiện bàn giao đặc biệt**: ví dụ chỉ bàn giao ở cổng tòa nhà, POP/tập điểm, tầng kỹ thuật hoặc cần kéo cáp thêm vào rack khách hàng.
- **Có chi phí phát sinh**: phí hòa mạng, phí kéo cáp, phí hạ tầng tòa nhà, phí quản lý hạ tầng hoặc chi phí thiết bị đầu cuối.
- **Có rủi ro tiến độ**: thời gian khảo sát/triển khai dài hơn yêu cầu của Sales/khách hàng.

##### 2.2.2.6. Cách dùng task mẫu để training cho SA

Khi dùng task mẫu để training, nên yêu cầu SA thực hành theo 4 bước:

1. Gạch chân các thông tin bắt buộc: khách hàng, địa chỉ, loại kênh, băng thông, IP, thiết bị, hạ tầng, ISP ưu tiên.
2. Xác định thông tin nào còn thiếu và cần hỏi lại Sales/TSL.
3. Viết lại yêu cầu ngắn gọn để gửi ISP nhưng vẫn giữ nguyên tiêu chí kỹ thuật quan trọng.
4. Đọc phản hồi ISP và tóm tắt lại cho Sales/TSL theo hướng: ISP nào đáp ứng, chi phí/điều kiện gì, rủi ro gì, bước tiếp theo là gì.

Ví dụ task thuê kênh TSL đã tạo cho SA:

- ![Ví dụ task thuê kênh](images/thue-kenh/thue-kenh-vd1.png)
#### 2.2.3. Thuật ngữ liên quan đến thuê kênh
- IP public tĩnh và IP public động.
**IP public tĩnh**: Là địa chỉ IP được cài đặt thủ công để định danh thiết bị mạng, không bao giờ thay đổi trừ khi có sự can thiệp cài đặt lại.
**IP public động**: Là địa chỉ IP được gán tự động mỗi khi thiết bị kết nối vào mạng, địa chỉ này có thể thay đổi theo thời gian (ví dụ: sau khi khởi động lại modem, router hoặc do ISP quy định).
Ghi chú: Các kênh internet NetNam thuê để triển khai dịch vụ đều cần phải có IP tĩnh để đảm bảo khả năng kết nối ổn định và xác định được thiết bị cần quản trị (việc chọn gói thuê internet có sẵn IP tĩnh hay gói ip động & mua thêm IP tĩnh tùy thuộc vào chi phí dự toán của Sales cho từng case cụ thể).
- GPON và AON:

  Khi thuê kênh từ ISP, SA/Sales thường sẽ gặp hai kiểu hạ tầng là **GPON** và **AON**. Không cần hiểu quá sâu về kỹ thuật, có thể nhớ nhanh như sau:

  - **GPON**: Thường có thêm một thiết bị của ISP gọi là **GPON ONT** hoặc **GPON Router**. Thiết bị này thường mang logo/thông tin của ISP như Viettel, VNPT, FPT...
  - **AON**: Thường không có thiết bị GPON ONT ở phía khách hàng. Cách bàn giao thường "sạch" hơn, phù hợp hơn với các kênh doanh nghiệp yêu cầu ổn định và dễ quản lý.

  Từ góc nhìn SA/Sales, cách phân biệt dễ nhất là nhìn tại tủ rack hoặc điểm bàn giao:

  - Nếu thấy có thêm thiết bị GPON ONT/Router của ISP thì nhiều khả năng là kênh thuê trên hạ tầng GPON.
  - Nếu không có thiết bị GPON ONT và ISP bàn giao trực tiếp bằng converter/SFP/cáp quang theo phương án riêng thì có thể là AON.

  Lưu ý: Khi NetNam thuê kênh OFFNET từ ISP, thiết bị GPON ONT do ISP cung cấp có thể làm khách hàng thắc mắc vì sao dịch vụ NetNam lại xuất hiện thiết bị mang logo nhà mạng khác. Với các tình huống này, SA/Sales cần nắm trước để giải thích hoặc trao đổi nội bộ về cách xử lý hình ảnh/logo nếu cần.

  Hình ảnh minh họa:

  - ONNET không thuê kênh: ![ONNET không thuê kênh](images/thue-kenh/onnet-khong-thue-kenh.png)
  - OFFNET thuê AON: ![OFFNET thuê AON](images/thue-kenh/offnet-thue-aon.png)
  - OFFNET thuê GPON: ![OFFNET thuê GPON](images/thue-kenh/offnet-thue-gpon.png)
  - OFFNET thuê GPON, cần lưu ý che logo ISP: ![OFFNET thuê GPON phải che logo Viettel](images/thue-kenh/off-thue-gpon-phai-che-logo-viettel.jpg)
  - Ví dụ task thuê kênh: ![Ví dụ task thuê kênh](images/thue-kenh/thue-kenh-vd1.png)

- Vị trí bàn giao cáp/kênh:

  **Vị trí bàn giao cáp** là nơi ISP hoặc đối tác bàn giao đường truyền cho NetNam/khách hàng. Vị trí này rất quan trọng vì nó ảnh hưởng trực tiếp đến chi phí triển khai, thời gian triển khai và trách nhiệm phối hợp giữa NetNam, ISP, đơn vị quản lý hạ tầng và khách hàng.

  Có thể hiểu đơn giản:

  - Nếu ISP bàn giao càng gần rack/tủ thiết bị của khách hàng thì càng ít việc phát sinh.
  - Nếu ISP chỉ bàn giao ở cổng nhà máy, tập điểm cáp, tầng kỹ thuật hoặc POP gần khách hàng thì có thể phát sinh thêm chi phí kéo cáp, khảo sát hạ tầng, xin phép tòa nhà/khu công nghiệp hoặc phối hợp INF.

  **1. Khu công nghiệp, nhà máy, nhà xưởng**

  Các vị trí bàn giao thường gặp:

  - **Tập điểm cáp/POP gần khách hàng**: Cần xin định vị tập điểm và thông tin kỹ thuật từ ISP để INF khảo sát chi phí kéo cáp từ tập điểm về rack khách hàng.
  - **Cổng nhà máy/nhà xưởng**: ISP chỉ bàn giao đến cổng. NetNam/INF cần khảo sát phần kéo cáp từ cổng vào rack khách hàng.
  - **Tại rack/tủ thiết bị khách hàng**: Đây là tình huống thuận lợi nhất, thường không phát sinh thêm chi phí kéo cáp nội bộ.

  Lưu ý: **Chi phí hòa mạng luôn phải có nếu ISP áp dụng. Chi phí này không đồng nghĩa với chi phí kéo cáp/hạ tầng bên trong.** Nếu cần kéo cáp từ tập điểm/cổng/tầng kỹ thuật vào rack khách hàng thì có thể phát sinh thêm chi phí triển khai hạ tầng.

  **2. Khu vực trong thành phố, tòa nhà văn phòng**

  Các vị trí bàn giao thường gặp:

  - **Tập điểm cáp ở cổng tòa nhà hoặc trong khuôn viên tòa nhà**: Cần xin thông tin kỹ thuật để INF khảo sát phần kéo cáp từ tập điểm vào rack khách hàng.
  - **Tập điểm cáp ở tầng kỹ thuật**: Thường do đơn vị quản lý hạ tầng tòa nhà quy định, ví dụ Bồ Câu, Sao Phương Nam, Thiên Sứ, Sơn Hà, QTSC... Sau khi đơn vị này triển khai tuyến cáp bên trong, có thể phát sinh phí hạ tầng hoặc phí hoa hồng theo doanh thu hàng tháng tùy từng tòa nhà/đơn vị quản lý.
  - **Bàn giao tại rack/tủ thiết bị khách hàng**: Đây là tình huống thuận lợi nhất, thường không phát sinh thêm chi phí kéo cáp nội bộ hoặc phí hoa hồng hạ tầng.

- Thời gian khảo sát, thời gian triển khai, thời gian cam kết:

  Các mốc thời gian này phụ thuộc vào SLA nội bộ, yêu cầu của Sales, khả năng đáp ứng của ISP, điều kiện hạ tầng tại địa điểm và mức độ phối hợp của khách hàng/tòa nhà/khu công nghiệp.

  SA cần theo dõi tối thiểu các mốc sau:

  - Khi nào gửi yêu cầu khảo sát cho ISP?
  - Khi nào ISP phản hồi khả năng đáp ứng?
  - Có cần khảo sát thực địa không?
- Khi nào có báo giá/chi phí triển khai?
- Khi nào dự kiến bàn giao kênh?
- Có rủi ro trễ tiến độ cần báo lại Sales/TSL không?

#### 2.2.4. Khảo sát hướng cáp và các phân đoạn hạ tầng cần nắm

Khi xử lý thuê kênh hoặc phối hợp khảo sát hạ tầng, SA không cần hiểu sâu cách kéo cáp như kỹ thuật/INF, nhưng cần nắm được đường truyền đi qua những phân đoạn nào. Việc này giúp SA hiểu vì sao có chi phí phát sinh, vì sao cần khảo sát thêm, vì sao có trường hợp ONNET/OFFNET và vì sao tiến độ triển khai có thể phụ thuộc vào nhiều bên.

##### 2.2.4.1. Các phân đoạn cáp cần nắm

Một tuyến dịch vụ từ khách hàng đi ra Internet/NetNam có thể hình dung thành 3 phân đoạn chính:

1. **Cáp bên trong tòa nhà**
   - Là đoạn cáp từ rack/tủ thiết bị của khách hàng đi xuống điểm kết nối của tòa nhà, thường là MDP/tầng kỹ thuật/phòng kỹ thuật.
   - Đoạn này thường cần phối hợp với Ban quản lý tòa nhà, khách hàng và INF.
   - Nếu tòa nhà chưa có sẵn tuyến cáp phù hợp, có thể phát sinh khảo sát và chi phí kéo cáp bên trong.

2. **Cáp bên ngoài tòa nhà**
   - Là đoạn cáp từ tòa nhà/điểm bàn giao ra POP, trạm trung chuyển hoặc hạ tầng của NetNam/ISP.
   - Đoạn này có thể là cáp ngầm, cáp treo hoặc đi theo tuyến hạ tầng có sẵn.
   - Nếu NetNam không có cáp/hạ tầng tại khu vực, có thể phải thuê kênh từ ISP/đối tác.

3. **CORE NetNam đi Internet**
   - Là phần hạ tầng mạng lõi của NetNam kết nối ra Internet trong nước/quốc tế.
   - Với Sales/SA, phần này thường đã có bảng giá theo băng thông.
   - Cần lưu ý: từ góc nhìn NetNam, băng thông thuê kênh cần lớn hơn hoặc phù hợp với tổng nhu cầu băng thông trong nước và quốc tế.

Hình minh họa:

- Phân đoạn hạ tầng cáp: ![Phân đoạn hạ tầng cáp](vi-du-2-huong-cap/1-%20phan-doan-ha-tang-cap.png)

SA cần rút ra:

- Khi Sales báo giá sơ bộ, cần hiểu báo giá có thể chưa bao gồm chi phí bên trong tòa nhà.
- Nếu cần khảo sát chính xác, thời gian có thể kéo dài hơn vì phải kiểm tra cả bên trong và bên ngoài tòa nhà.
- Nếu NetNam có cáp: INF/BQL có thể khảo sát và dự toán.
- Nếu NetNam không có cáp: SA/CR cần khảo sát thuê kênh từ ISP.

##### 2.2.4.2. Cách hiểu ONNET qua hướng cáp

ONNET là tình huống NetNam có khả năng chủ động hơn về hạ tầng để kết nối đến site khách hàng. Trong ví dụ hướng cáp, tòa nhà có thể kết nối về các POP của NetNam theo các hướng khác nhau.

Ví dụ dễ hiểu:

- Cáp từ trong tòa nhà đi ra một hướng đến POP 1.
- Có thể có thêm hướng khác đi đến POP 2.
- Điểm kết nối tại chân tòa nhà/MDP là nơi cáp trong tòa nhà gặp tuyến cáp bên ngoài.

Hình minh họa:

- Hướng cáp ONNET: ![Hướng cáp ONNET](vi-du-2-huong-cap/2-huong-cap-onnet.png)

SA cần chú ý:

- ONNET không có nghĩa là không phát sinh chi phí. Vẫn có thể có chi phí cáp bên trong tòa nhà, vật tư, nhân công hoặc phối hợp BQL.
- Nếu có 2 hướng về 2 POP khác nhau, đây là thông tin tốt cho phương án dự phòng/backup.
- Cần ghi nhận điểm kết nối/MDP, hướng đi cáp và vị trí rack khách hàng nếu thông tin này ảnh hưởng đến triển khai hoặc nghiệm thu.

##### 2.2.4.3. Cách hiểu ONNET/OFFNET theo hướng cáp ngầm, cáp treo và tunnel

Khi khảo sát bên ngoài tòa nhà, hướng cáp có thể đi theo nhiều hình thức khác nhau:

- **Cáp ngầm**: đi trong hầm cáp, bể cáp, manhole dọc vỉa hè/đường.
- **Cáp treo**: đi trên trụ điện hoặc tuyến cáp treo dọc đường.
- **Cáp trong tòa nhà**: đi từ rack/tầng khách hàng xuống MDP hoặc điểm kết nối tại chân tòa nhà.

Hình minh họa:

- Hướng cáp ONNET/OFFNET, ngầm/treo: ![Hướng cáp ONNET OFFNET ngầm treo](vi-du-2-huong-cap/2-huong-cap-onnet-offnet-ngam-treo.png)

SA cần rút ra:

- Nếu cáp đi ngầm, có thể liên quan đến hầm cáp, manhole, tuyến đường, giấy phép hoặc thời gian khảo sát dài hơn.
- Nếu cáp đi treo, có thể phụ thuộc vào tuyến trụ điện, đơn vị quản lý hạ tầng và điều kiện thi công.
- Nếu một hướng do NetNam chủ động và hướng khác phải thuê ISP, SA cần tách rõ đâu là phần NetNam xử lý, đâu là phần thuê kênh/đối tác.

**Diễn giải thêm: OFFNET kết nối về POP NetNam bằng cách nào?**

Khi làm OFFNET, không phải lúc nào NetNam cũng có sẵn cáp vật lý đi trực tiếp từ site khách hàng về POP NetNam. Trong một số trường hợp, NetNam phải thuê hạ tầng của ISP/đối tác để đưa kết nối từ site khách hàng đến một điểm mạng của ISP, sau đó dùng cơ chế kết nối logic như **tunnel** để đưa lưu lượng về POP/hệ thống NetNam.

Có thể hiểu đơn giản:

> OFFNET qua tunnel là cách NetNam "mượn đường" của ISP/Internet ở một đoạn, sau đó dùng tunnel để kết nối logic về mạng NetNam, giúp dịch vụ vẫn được quản lý và vận hành theo phương án của NetNam.

Ví dụ trong hình:

- Từ tòa nhà đi về POP 01 của NetNam bằng hướng cáp ngầm.
- Một hướng khác từ tòa nhà/MDP đi đến POP 02 của ISP OFFNET bằng tuyến thuê từ ISP.
- Từ POP 02 của ISP OFFNET đi tiếp về POP 03 của NetNam thông qua tunnel qua Internet.

Hình minh họa:

- OFFNET qua tunnel: ![OFFNET qua tunnel](vi-du-2-huong-cap/2-cap-onnet-offnet-tunnel.png)

SA cần chú ý:

- Khi nghe "OFFNET", không nên chỉ hiểu là "NetNam không có cáp"; cần hiểu thêm là NetNam vẫn có cách đưa kết nối về hệ thống NetNam thông qua ISP/đối tác.
- Cần làm rõ phần nào do ISP cung cấp, phần nào do NetNam cấu hình/vận hành.
- Cần xác định điểm bàn giao: ISP bàn giao ở đâu, NetNam nhận ở đâu, khách hàng nghiệm thu tại đâu.
- Nếu khách hàng hỏi vì sao có ISP khác tham gia, SA có thể giải thích ở mức đơn giản: NetNam thuê một đoạn hạ tầng của ISP để hoàn tất kết nối tại khu vực NetNam chưa chủ động hạ tầng.
- Nếu phương án có tunnel, SA nên hỏi TSL/Techsales xem thông tin này có cần đưa vào SOW, task triển khai hoặc phần giải thích nội bộ hay không.

##### 2.2.4.4. Các sự cố thường gặp trên từng phân đoạn

Khi dịch vụ gặp sự cố, nguyên nhân có thể nằm ở nhiều phân đoạn khác nhau. SA không cần tự xử lý kỹ thuật, nhưng cần hiểu để biết vì sao cần phối hợp nhiều bên và vì sao thời gian xử lý có thể khác nhau.

Hình minh họa:

- Các sự cố thường gặp: ![Các sự cố thường gặp](vi-du-2-huong-cap/cac-su-co-thuong-gap.png)

Các nhóm sự cố thường gặp:

1. **Cáp bên trong tòa nhà**
   - Động vật cắn cáp.
   - Cáp bị cắm nhầm hoặc đấu nhầm.
   - Đầu tủ lão hóa.
   - Hạ tầng cáp cũ, rỉ sét.
   - Giàn nhảy/cáp tòa nhà gặp sự cố.

2. **Cáp bên ngoài tòa nhà**
   - Sạt lở hố gây ảnh hưởng tuyến cáp.
   - Thi công/đào đường làm đứt cáp.
   - Cáp bị cắt nhầm hoặc mất cáp.
   - Sửa chữa đường, bê mảng cáp, xe tải làm sập/cấn tuyến cáp.
   - Hạ tầng viễn thông bị cháy nổ.

3. **CORE NetNam/Internet**
   - Thiết bị tại trạm NetNam có lỗi, dù ít gặp.
   - Hướng quốc tế hoặc kết nối Internet thay đổi, cần tối ưu lại.
   - Máy chủ dịch vụ bên ngoài, ví dụ Zoom hoặc nền tảng cloud, gặp sự cố.
   - ISP đối tác hoặc ISP quốc tế tối ưu tuyến, thay đổi hướng hoặc gặp sự cố.

SA cần rút ra:

- Không phải sự cố nào cũng nằm ở NetNam hoặc ở thiết bị khách hàng.
- Cần xác định sự cố thuộc phân đoạn nào để phối hợp đúng bên: khách hàng/BQL/INF/ISP/TSL/NOC.
- Khi khách hàng hỏi tiến độ xử lý, SA cần biết sự cố đang nằm ở đoạn nào để giải thích hợp lý.
- Với các dịch vụ quan trọng, backup link hoặc hướng cáp dự phòng giúp giảm rủi ro gián đoạn.

### 2.3. Triển khai

Sau khi hợp đồng/phụ lục/SOW và phương án kinh doanh đã tương đối rõ, bước triển khai là giai đoạn chuyển thông tin từ hồ sơ bán hàng sang hành động thực tế tại địa điểm khách hàng.

Với Sales Admin, mục tiêu không phải là tự triển khai kỹ thuật, mà là hiểu đủ để:

- Đọc đúng yêu cầu triển khai.
- Kiểm tra thông tin đã đủ chưa.
- Biết nội dung nào liên quan đến hợp đồng, BOM, thuê kênh và tiến độ.
- Phối hợp đúng với Sales, TSL/Techsales, kỹ thuật triển khai, ISP/đối tác và khách hàng.
- Theo dõi các mốc quan trọng cho đến khi bàn giao/nghiệm thu.

#### 2.3.1. Hiểu yêu cầu triển khai

Yêu cầu triển khai là thông tin dùng để các bộ phận liên quan bắt đầu thực hiện dịch vụ cho khách hàng. Một yêu cầu triển khai thường cần trả lời được các câu hỏi sau:

- Khách hàng là ai?
- Dịch vụ nào sẽ được triển khai?
- Triển khai tại địa điểm nào?
- Ai là đầu mối liên hệ phía khách hàng?
- Sales/AM phụ trách là ai?
- TSL/Techsales phụ trách phương án là ai?
- Có thuê kênh từ ISP/đối tác không?
- Có thiết bị/vật tư nào cần chuẩn bị không?
- Có yêu cầu về IP, cấu hình, backup hoặc điểm bàn giao không?
- Khi nào cần khảo sát, triển khai, bàn giao và nghiệm thu?

Từ góc nhìn Sales Admin, task triển khai cần được đọc như một "bản chuyển giao công việc" từ giai đoạn bán hàng sang giai đoạn thực hiện. Nếu thông tin trong task chưa rõ, SA cần hỏi lại trước khi chuyển bước, vì thiếu thông tin ở giai đoạn này có thể làm chậm triển khai hoặc gây hiểu nhầm phạm vi dịch vụ.

Các nguồn thông tin SA cần đối chiếu khi đọc yêu cầu triển khai:

- **Hợp đồng/phụ lục/SOW**: cho biết NetNam đã cam kết cung cấp gì cho khách hàng.
- **Bảng giá/dự toán kinh doanh**: cho biết dịch vụ và chi phí đã được Sales chốt theo phương án nào.
- **BOM của TSL/Techsales**: cho biết thiết bị, vật tư, thuê kênh, chi phí triển khai hoặc hạng mục kỹ thuật liên quan.
- **Task thuê kênh/kết quả khảo sát ISP**: cho biết địa điểm này ONNET/OFFNET, ISP nào đáp ứng, vị trí bàn giao và thời gian dự kiến.
- **Task triển khai**: cho biết thông tin thực hiện cụ thể, đầu mối phối hợp, kế hoạch thời gian và các lưu ý khi triển khai.

#### 2.3.2. Các thuật ngữ triển khai SA cần hiểu theo góc nhìn kinh doanh

##### Hạ tầng ONNET

ONNET là tình huống NetNam có khả năng chủ động cung cấp hạ tầng vật lý hoặc có sẵn phương án triển khai tại địa điểm khách hàng.

Với Sales Admin, có thể hiểu đơn giản:

> ONNET là phương án NetNam chủ động hơn về hạ tầng, thường ít phụ thuộc hơn vào ISP/đối tác bên ngoài.

SA cần chú ý:

- ONNET không có nghĩa là không cần kiểm tra thông tin triển khai.
- Vẫn cần xác nhận địa điểm, điểm bàn giao, thiết bị, vật tư, lịch triển khai và điều kiện nghiệm thu.
- Nếu có chi phí hạ tầng/INF hoặc vật tư phát sinh, cần đối chiếu với BOM/dự toán.

##### Hạ tầng OFFNET

OFFNET là tình huống NetNam không chủ động được hạ tầng vật lý tại địa điểm khách hàng và cần thuê kênh hoặc phối hợp với ISP/đối tác.

Với Sales Admin, có thể hiểu đơn giản:

> OFFNET là phương án cần thêm một bên thứ ba tham gia vào quá trình cung cấp dịch vụ, thường là ISP hoặc đơn vị quản lý hạ tầng.

SA cần chú ý:

- Cần theo dõi task thuê kênh và phản hồi ISP.
- Cần biết ISP bàn giao tại đâu: cổng tòa nhà, tập điểm cáp, tầng kỹ thuật hay rack khách hàng.
- Có thể phát sinh chi phí thuê kênh, phí hòa mạng, phí kéo cáp, phí hạ tầng tòa nhà hoặc chi phí triển khai nội bộ.
- Tiến độ triển khai có thể phụ thuộc vào ISP, tòa nhà, khu công nghiệp hoặc khách hàng.

##### Backup link / đường dự phòng

Backup link là tuyến dự phòng cho dịch vụ chính, dùng khi khách hàng cần tăng độ ổn định hoặc giảm rủi ro gián đoạn.

Với Sales Admin, cần hiểu:

- Backup có thể là một đường truyền thứ hai, một kênh thuê từ ISP khác, hoặc giải pháp dự phòng như 5G2B/LEO tùy phương án.
- Backup có thể ảnh hưởng đến chi phí, thiết bị, cấu hình, hợp đồng và thời gian triển khai.
- Nếu hợp đồng hoặc bảng giá có ghi backup, SA cần kiểm tra BOM/task triển khai đã thể hiện phần backup chưa.

##### IP và thông tin cấu hình liên quan

IP và thông tin cấu hình là dữ liệu kỹ thuật cần để bàn giao và vận hành dịch vụ. SA không cần tự cấu hình, nhưng cần biết thông tin này có ảnh hưởng đến hồ sơ và bàn giao.

SA cần chú ý:

- Có yêu cầu IP public tĩnh không?
- Có bao nhiêu IP?
- Thông tin IP có cần ghi trong hợp đồng, phụ lục, biên bản bàn giao hoặc email xác nhận không?
- Nếu thuê kênh từ ISP, ISP có đáp ứng IP public tĩnh theo yêu cầu không?

##### Điểm bàn giao dịch vụ

Điểm bàn giao là vị trí NetNam/ISP hoàn tất việc bàn giao dịch vụ cho khách hàng.

Ví dụ:

- Tủ rack của khách hàng.
- Phòng server.
- Tầng kỹ thuật.
- Cổng tòa nhà/nhà máy.
- POP/tập điểm cáp gần khách hàng.

Với Sales Admin, điểm bàn giao rất quan trọng vì ảnh hưởng đến:

- Chi phí kéo cáp hoặc hạ tầng bên trong.
- Trách nhiệm của NetNam, ISP, tòa nhà và khách hàng.
- Điều kiện nghiệm thu.
- Rủi ro phát sinh trong triển khai.

##### Thiết bị chuẩn và thiết bị ngoài chuẩn

**Thiết bị chuẩn** là thiết bị NetNam đã có sẵn hoặc đã được chuẩn hóa cho các kịch bản triển khai thông thường.

Với SA/Sales, có thể hiểu:

> Thiết bị chuẩn là thiết bị đã nằm trong phương án quen thuộc, thường dễ chuẩn bị hơn và ít phát sinh thủ tục mua sắm hơn.

**Thiết bị ngoài chuẩn** là thiết bị NetNam không có sẵn, hoặc khách hàng/Sales/phương án kỹ thuật yêu cầu thiết bị khác với danh mục chuẩn.

SA cần chú ý:

- Thiết bị ngoài chuẩn có thể cần mua sắm.
- Có thể ảnh hưởng đến thời gian triển khai.
- Có thể cần phê duyệt chi phí hoặc thủ tục nội bộ.
- Cần kiểm tra trong BOM xem thiết bị đã được ghi rõ là chuẩn hay ngoài chuẩn chưa.

##### Vật tư, cáp, module, phụ kiện

Đây là các thành phần phục vụ việc triển khai thực tế tại site, ví dụ:

- Dây cáp.
- Module/SFP.
- Converter.
- Phụ kiện rack.
- Patch cord.
- Vật tư kéo cáp.

Với SA, nhóm này cần được nhìn như chi phí và điều kiện triển khai, không chỉ là thuật ngữ kỹ thuật. Nếu thiếu vật tư hoặc chưa tính chi phí, quá trình triển khai có thể bị chậm hoặc phát sinh thêm dự toán.

##### Yêu cầu phối hợp với khách hàng/đối tác/ISP

Một số việc triển khai không thể hoàn tất nếu thiếu phối hợp từ bên ngoài NetNam.

SA cần kiểm tra:

- Khách hàng đã xác nhận lịch khảo sát/triển khai chưa?
- Có người mở cửa/phối hợp tại site không?
- Tòa nhà/khu công nghiệp có yêu cầu đăng ký thi công không?
- ISP đã xác nhận lịch bàn giao chưa?
- Có cần giấy phép, danh sách nhân sự, thông tin xe, CCCD hoặc đăng ký trước không?
- Ai là người ký nghiệm thu sau khi hoàn tất?

#### 2.3.3. Các điểm SA cần kiểm tra trước và trong quá trình triển khai

Trước khi chuyển yêu cầu sang triển khai, SA nên kiểm tra theo checklist sau:

##### 1. Thông tin khách hàng và địa điểm

- Tên khách hàng đã đúng chưa?
- Địa chỉ triển khai có đầy đủ chưa?
- Có thông tin tầng/phòng/rack/cổng vào không?
- Có đầu mối liên hệ phía khách hàng chưa?

##### 2. Thông tin dịch vụ

- Dịch vụ cần triển khai là gì: DIA, truyền số liệu, SD-WAN, MISP, HSIA, NetCloudX hay dịch vụ khác?
- Dịch vụ có backup không?
- Có yêu cầu IP, băng thông, SLA hoặc thời gian hỗ trợ không?

##### 3. Thông tin hợp đồng/BOM/SOW

- Hợp đồng/phụ lục/SOW đã thể hiện đúng phạm vi chưa?
- BOM đã có đủ thiết bị, vật tư, thuê kênh, chi phí triển khai chưa?
- Có hạng mục nào trong BOM cần hỏi lại TSL/Techsales không?

##### 4. Thông tin thuê kênh/hạ tầng

- Site là ONNET hay OFFNET?
- Nếu OFFNET, ISP nào đang được chọn?
- ISP bàn giao ở đâu?
- Có phát sinh kéo cáp/hạ tầng bên trong không?
- Tiến độ thuê kênh có ảnh hưởng đến ngày triển khai không?

##### 5. Thiết bị và vật tư

- Thiết bị là chuẩn hay ngoài chuẩn?
- Thiết bị có sẵn trong kho hay cần mua sắm?
- Vật tư/cáp/module/phụ kiện đã được tính trong BOM chưa?
- Ai chịu trách nhiệm chuẩn bị thiết bị/vật tư?

##### 6. Kế hoạch thời gian

- Khi nào khảo sát?
- Khi nào triển khai?
- Khi nào dự kiến bàn giao?
- Có yêu cầu triển khai ngoài giờ/cuối tuần không?
- Có rủi ro chậm tiến độ cần báo Sales/khách hàng không?

##### 7. Điều kiện nghiệm thu

- Bàn giao dịch vụ tại đâu?
- Ai kiểm tra và xác nhận dịch vụ hoạt động?
- Ai ký nghiệm thu?
- Có cần biên bản bàn giao, thông tin IP, ảnh hiện trường hoặc tài liệu kèm theo không?

#### 2.3.4. Cách nhớ nhanh cho SA

Có thể nhớ phần triển khai bằng câu:

> "Triển khai là lúc SA kiểm tra xem hồ sơ bán hàng đã đủ điều kiện để kỹ thuật thực hiện và khách hàng nghiệm thu hay chưa."

SA không cần làm thay kỹ thuật, nhưng cần giữ vai trò điều phối hồ sơ và thông tin:

- Đúng khách hàng.
- Đúng dịch vụ.
- Đúng địa điểm.
- Đúng hạ tầng.
- Đúng thiết bị/vật tư.
- Đúng thời gian.
- Đúng điều kiện bàn giao/nghiệm thu.

## 3. Ví dụ thực tế

### 3.1. Ví dụ dịch vụ DIA ONNET

Mục tiêu của ví dụ này là giúp SA đọc một case DIA khi NetNam có khả năng chủ động hạ tầng/triển khai tại site khách hàng. Khi xem case, SA cần tập trung vào các điểm: dịch vụ DIA, băng thông, IP tĩnh, backup, thông tin khảo sát, BOM Techsales gửi và phần BOM hạ tầng/INF nếu có.

Nội dung cần quan sát:

- Dịch vụ cần khảo sát/triển khai là DIA.
- Thông tin khách hàng, địa điểm, người liên hệ và AM phụ trách.
- Thông số dịch vụ như băng thông, IP tĩnh, backup.
- BOM TSL gửi để Sales/SA hiểu cấu phần chi phí và thiết bị.
- BOM hạ tầng/INF nếu case có phần hạ tầng liên quan.

Hình ảnh và file nguồn:

- Danh sách task khảo sát: ![DIA ONNET - danh sách task khảo sát](vi-du-tinh-huong/dia-onnet/cac-task-khao-sat.png)
- Chi tiết phiếu/ticket khảo sát DIA ONNET: ![DIA ONNET - ticket khảo sát](vi-du-tinh-huong/dia-onnet/dia-onnet.png)
- BOM TSL gửi: ![DIA ONNET - BOM TSL gửi](vi-du-tinh-huong/dia-onnet/bom-tsl-gui.png)
- BOM hạ tầng/INF: ![DIA ONNET - BOM hạ tầng INF](vi-du-tinh-huong/dia-onnet/bom-ha-tang-inf.png)
- File Excel BOM DIA: [Shopee Site SaiGon Centre_BOM DIA.xlsx](vi-du-tinh-huong/dia-onnet/Shopee%20Site%20SaiGon%20Centre_BOM%20DIA.xlsx)

SA cần rút ra:

- Không chỉ đọc tên dịch vụ, cần đối chiếu thông số DIA với BOM và thông tin khảo sát.
- Nếu có backup, cần kiểm tra backup đã thể hiện trong BOM/phương án hay chưa.
- Nếu có BOM hạ tầng/INF, cần xem có chi phí hoặc đầu việc hạ tầng nào ảnh hưởng đến hợp đồng, dự toán hoặc kế hoạch triển khai.

### 3.2. Ví dụ dịch vụ DIA OFFNET

Mục tiêu của ví dụ này là giúp SA đọc một case DIA khi phải thuê kênh/khảo sát hạ tầng từ ISP hoặc đối tác. Đây là case phù hợp để luyện cách liên kết giữa phiếu khảo sát, BOM Techsales, task thuê kênh, phản hồi ISP và khảo sát tuyến cáp trong.

Nội dung cần quan sát:

- Dịch vụ khách hàng cần là DIA/ILL nhưng site thuộc tình huống cần khảo sát thuê kênh.
- Task thuê kênh phải nêu rõ loại kênh, địa chỉ, băng thông, IP public tĩnh, thiết bị dự kiến và hạ tầng AON/GPON.
- Phản hồi ISP cần được đọc theo hướng: ISP nào có hạ tầng, ISP nào không đáp ứng, có cần khảo sát thêm không, có phát sinh kéo cáp/tuyến nội bộ không.
- BOM Techsales gửi cần được đối chiếu với chi phí thuê kênh và chi phí hạ tầng phát sinh.

Hình ảnh và file nguồn:

- Danh sách các task khảo sát: ![DIA OFFNET - danh sách task khảo sát](vi-du-tinh-huong/dia-offnet/cac-tak-khao-sat.png)
- Ticket/phiếu khảo sát ban đầu: ![DIA OFFNET - ticket khảo sát](vi-du-tinh-huong/dia-offnet/ticket-khao-sat.png)
- BOM Techsales gửi: ![DIA OFFNET - BOM Techsales gửi](vi-du-tinh-huong/dia-offnet/bom-techsales-gui.png)
- Chi tiết task khảo sát thuê kênh: ![DIA OFFNET - chi tiết khảo sát thuê kênh](vi-du-tinh-huong/dia-offnet/chi-tiet-khao-sat-thue-kenh.png)
- Chi tiết nội dung task trả kết quả thuê kênh: ![DIA OFFNET - trả kết quả thuê kênh](vi-du-tinh-huong/dia-offnet/chi-tiet-noi-dung-task-tra-ket-qua.png)
- Chi tiết task khảo sát tuyến cáp trong: ![DIA OFFNET - khảo sát tuyến cáp trong](vi-du-tinh-huong/dia-offnet/chi-tiet-khao-sat-tuyen-cap-trong.png)
- Chi tiết nội dung task trả kết quả tuyến cáp trong: ![DIA OFFNET - trả kết quả tuyến cáp trong](vi-du-tinh-huong/dia-offnet/chi-tiet-noi-dung-task-tra-kq-tuyen-cap-trong.png)
- File Excel BOM FRAMAS VN: [BOM-FRAMAS VN.xlsx](vi-du-tinh-huong/dia-offnet/BOM-FRAMAS%20VN.xlsx)

SA cần rút ra:

- OFFNET thường kéo theo nhiều đầu mối hơn ONNET: Sales, TSL, ISP, INF và khách hàng.
- Cần phân biệt chi phí hòa mạng, chi phí thuê kênh, chi phí kéo cáp/hạ tầng bên trong và chi phí thiết bị/vật tư.
- Vị trí bàn giao cáp rất quan trọng vì quyết định có cần khảo sát thêm tuyến cáp từ tập điểm/cổng nhà máy đến rack khách hàng hay không.
- Phản hồi từ ISP phải được chuyển lại cho Sales/TSL để chọn phương án kinh doanh phù hợp, không chỉ lưu lại trong task.

### 3.3. Ví dụ dịch vụ MISP

Mục tiêu của ví dụ này là giúp SA đọc một case MISP và nhận diện những thông tin còn thiếu trước khi chuyển sang hợp đồng/SOW hoặc triển khai. Với MISP, trọng tâm không chỉ là tên dịch vụ mà là phạm vi NetNam sẽ quản trị, hình thức hỗ trợ, SLA, báo cáo và trách nhiệm phối hợp của khách hàng.

Nội dung cần quan sát:

- Phiếu/ticket khảo sát MISP có thông tin khách hàng, địa điểm và đầu mối liên hệ.
- Danh sách task giúp SA theo dõi trạng thái xử lý và các bước đã/đang thực hiện.
- File SOW MISP là nguồn quan trọng để xác định phạm vi công việc, đầu ra dịch vụ và trách nhiệm giữa NetNam với khách hàng.

Hình ảnh và file nguồn:

- Danh sách task MISP: ![MISP - danh sách task](vi-du-tinh-huong/misp/danh-sach-task.png)
- Ticket/phiếu khảo sát MISP: ![MISP - ticket khảo sát](vi-du-tinh-huong/misp/ticket-khao-sat.png)
- File Excel SOW MISP: [sow-misp.xlsx](vi-du-tinh-huong/misp/sow-misp.xlsx)

SA cần rút ra:

- Không nên chuyển bước chỉ vì đã có tên dịch vụ MISP; cần làm rõ phạm vi quản trị cụ thể.
- Cần xác định hệ thống/thiết bị nào nằm trong phạm vi: router, switch, server, firewall, Wi-Fi, email, người dùng cuối hoặc hạ tầng khác.
- Cần xác nhận hình thức hỗ trợ: từ xa, onsite, giờ hành chính, 24/7, định kỳ hay theo sự cố.
- SOW phải thể hiện rõ NetNam làm gì, khách hàng phối hợp gì, SLA/báo cáo ra sao và giới hạn phạm vi nào không bao gồm.

### 3.4. Minh họa dịch vụ Connectivity cốt lõi của NetNam

Mục tiêu của phần này là giúp SA nhìn nhanh các mô hình kết nối phổ biến trước khi đọc BOM, hợp đồng hoặc task triển khai. SA không cần phân tích sâu sơ đồ mạng, nhưng cần nhận ra dịch vụ đang thuộc loại kết nối nào và các thông tin nào có thể ảnh hưởng đến chi phí, tiến độ và phạm vi bàn giao.

#### 3.4.1. Internet doanh nghiệp/DIA

Hình minh họa: ![Internet đa upstream trong nước và quốc tế](vi-du-dich-vu/internet-da-upstream-trong-nuoc-quoc-te.png)

SA cần hiểu: đây là dịch vụ giúp khách hàng đi Internet qua hạ tầng NetNam, có thể có nhiều hướng upstream trong nước và quốc tế để tăng độ ổn định. Khi xử lý hồ sơ, cần chú ý băng thông, IP public tĩnh, SLA, địa điểm triển khai, backup link và thời hạn dịch vụ.

#### 3.4.2. MPLS/kênh truyền số liệu giữa 2 điểm

Hình minh họa: ![MPLS 2 điểm khách hàng qua NetNam Core](vi-du-dich-vu/mpls-2-diem-kh-netnam-core.png)

SA cần hiểu: đây là dịch vụ kết nối riêng giữa các điểm của khách hàng, ví dụ văn phòng chính và chi nhánh. Khi xử lý hồ sơ, cần kiểm tra điểm đầu, điểm cuối, băng thông, thời gian triển khai, thiết bị bàn giao, vị trí bàn giao và có phát sinh thuê kênh/hạ tầng tại từng site không.

#### 3.4.3. MPLS liên vùng Hà Nội - Hồ Chí Minh

Hình minh họa: ![MPLS Hà Nội Hồ Chí Minh qua 2 core NetNam](vi-du-dich-vu/mpls-ha-noi-hcm-2-core-netnam.png)

SA cần hiểu: đây là mô hình kết nối nhiều vùng địa lý, thường liên quan đến nhiều đầu mối triển khai và có thể phát sinh thuê kênh hoặc phối hợp hạ tầng tại từng địa điểm. SA cần theo dõi kỹ địa chỉ site, tiến độ khảo sát, phản hồi ISP/đối tác và điều kiện nghiệm thu từng đầu.

#### 3.4.4. Cloud Connect

Hình minh họa: ![Cloud Connect HCM Singapore qua NetNam Core](vi-du-dich-vu/cloud-connect-hcm-singapore-netnam-core.png)

SA cần hiểu: đây là mô hình kết nối từ site hoặc hệ thống của khách hàng lên nền tảng cloud/data center quốc tế thông qua hạ tầng NetNam. Khi xử lý hồ sơ, cần chú ý điểm kết nối tại Việt Nam, điểm/cloud cần kết nối, băng thông, thời hạn dịch vụ, thông tin kỹ thuật cần xác nhận với Techsales và các điều kiện bàn giao.
