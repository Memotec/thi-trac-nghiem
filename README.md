Chào bạn, với tư cách là chuyên gia giảng viên kỹ thuật **VCCS**, tôi đã biên soạn bộ câu hỏi trắc nghiệm chuyên sâu dựa trên tài liệu hệ thống **SITTI** **MULTIFONO**® **M800IP** và dự án **CE24094**. Do số lượng yêu cầu là **150** câu rất lớn, để đảm bảo chất lượng giải tiết chi tiết và độ chính xác cao nhất, tôi sẽ gửi đến bạn Phần 1 (25 câu đầu tiên) tập trung vào Nguyên lý, Kiến trúc mạng và Phần cứng.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 1) Câu 1: Triết lý thiết kế quan trọng nhất của hệ thống **MULTIFONO**® **M800IP** để đảm bảo tính sẵn sàng cao là gì? A. Xử lý tập trung dữ liệu tại một máy chủ duy nhất. B. Cấu trúc mô-đun và xử lý phân tán (Distributed Processing). C. Sử dụng duy nhất kết nối vô tuyến analog. D. Loại bỏ hoàn toàn các cấu trúc dự phòng để tăng tốc độ. Đáp án đúng: B Giải thích: Hệ thống phân tán *trí thông minh* xuống từng card và bàn **CWP**, giúp tránh điểm lỗi đơn lẻ (**SPF**). Mục đích kiến thức: Hiểu triết lý vận hành cốt lõi của hệ thống VoIP **VCS**. Ghi nhớ nhanh: Distributed Intelligence = No Single Point of Failure. Mức độ: Cơ bản. Câu 2: Trong dự án **CE24094**, giao thức dự phòng nào được sử dụng trên các Switch Moxa **IKS**-**6728A** để đảm bảo khôi phục mạng nhanh? A. Spanning Tree Protocol (**STP**). B. Moxa Turbo Ring v2. C. Border Gateway Protocol (**BGP**). D. **OSPF**. Đáp án đúng: B Giải thích: Turbo Ring v2 là giao thức độc quyền của Moxa cho phép khôi phục đường truyền cực nhanh khi có sự cố đứt cáp. Mục đích kiến thức: Nắm vững hạ tầng mạng xương sống của **VCS**. Ghi nhớ nhanh: Moxa Switch + Ring = Turbo Ring v2. Mức độ: Trung bình. Câu 3: Card M/**MPI**.**2066** trong hệ thống **M800IP** có khả năng quản lý tối đa bao nhiêu phiên IP (IP sessions)? A. 2 phiên. B. 4 phiên. C. 8 phiên (nếu việc bình chọn tín hiệu do đài radio thực hiện). D. 30 phiên. Đáp án đúng: C Giải thích: **MPI**.**2066** hỗ trợ tối đa 8 phiên IP hoặc 8 radio IP (**4TX**+**4RX**). Mục đích kiến thức: Xác định năng lực xử lý của card giao diện vô tuyến. Ghi nhớ nhanh: **MPI**.**2066** = Max 8 IP sessions. Mức độ: Trung bình. Câu 4: Khi đèn **LED** L1 trên mặt trước card **MPI**/R sáng ĐỎ ổn định, điều này chỉ thị lỗi gì? A. Lỗi giao tiếp với đài vô tuyến. B. Phần mềm cơ bản đang chạy bình thường. C. Lỗi cấu hình, lỗi phần cứng hoặc lỗi phần mềm hệ thống. D. Card đang ở chế độ dự phòng (Standby). Đáp án đúng: C Giải thích: Đèn L1 đỏ là chỉ báo lỗi hệ thống/phần cứng/phần mềm chung của card. Mục đích kiến thức: Kỹ năng chẩn đoán lỗi qua đèn chỉ thị **LED** (**SOP** bảo trì). Ghi nhớ nhanh: L1 Đỏ = System/HW/SW Error. Mức độ: Trung bình. Câu 5: Trong kiến trúc nguồn của dự án **CE24094**, hệ thống sử dụng bao nhiêu đường nguồn nhập liệu chính? A. Chỉ 1 đường AC. B. 2 đường AC và 1 đường DC +24Vdc dự phòng. C. 4 đường DC từ ắc quy. D. 3 đường AC từ các nguồn lưới khác nhau. Đáp án đúng: B Giải thích: Hệ thống kết hợp 2 đường AC qua bộ chỉnh lưu và 1 đường DC trực tiếp từ ắc quy khách hàng qua bộ Diode rơ-le PA/DA/BT-40. Mục đích kiến thức: Hiểu nguyên lý dự phòng nguồn điện (Triple Redundancy). Ghi nhớ nhanh: Nguồn **VCS** = 2 AC + 1 DC dự phòng. Mức độ: Nâng cao. Câu 6: Để cấu hình các phím chức năng và layout hiển thị trên bàn **CWP**, kỹ thuật viên sử dụng ứng dụng nào trong **MMS**? A. System Editor. B. Router Editor. C. Keyboard Editor. D. Alarm Manager. Đáp án đúng: C Giải thích: Keyboard Editor chuyên trách việc thiết kế giao diện đồ họa, gán phím radio/tel cho các Role. Mục đích kiến thức: Phân biệt chức năng các phần mềm quản lý **MMS**. Ghi nhớ nhanh: Cấu hình phím = Keyboard Editor. Mức độ: Cơ bản. Câu 7: Tính năng ***PTT** Timeout* trong **M800IP** có tác dụng gì? A. Tự động nhấn **PTT** khi có tín hiệu thoại. B. Tự động ngắt phát sau một khoảng thời gian cài đặt (5-255s) để bảo vệ kênh. C. Giới hạn thời gian đàm thoại điện thoại. D. Tăng công suất phát của đài vô tuyến. Đáp án đúng: B Giải thích: Giúp ngăn chặn việc kẹt phím **PTT** gây chiếm dụng kênh liên tục. Mục đích kiến thức: An toàn khai thác và bảo vệ hạ tầng vô tuyến. Ghi nhớ nhanh: **PTT** Timeout = Failsafe **PTT**. Mức độ: Trung bình. Câu 8: Card M/**BSS**.**2066** thực hiện chức năng chính nào dưới đây? A. Chuyển đổi thoại analog sang VoIP. B. Lựa chọn tín hiệu thu tốt nhất (Best Signal Selection) từ nhiều trạm thu. C. Cấp địa chỉ IP động cho hệ thống. D. Điều khiển hướng quay của ăng-ten HF. Đáp án đúng: B Giải thích: **BSS** sử dụng thuật toán để đánh giá chất lượng tín hiệu và chọn kênh tốt nhất cho **KSVKL**. Mục đích kiến thức: Hiểu nguyên lý hoạt động của khối xử lý bình chọn tín hiệu. Ghi nhớ nhanh: **BSS** = Best Signal Selection. Mức độ: Cơ bản. Câu 9: Trong dự án **CE24094**, các card **MPI**/R của hệ thống **MAIN** được phân bổ như thế nào để dự phòng? A. Tất cả cắm vào tủ **RRT1**. B. Chia đều luồng **MAIN** vào tủ **RRT1** và luồng **STANDBY** vào tủ **RRT3**. C. Cắm vào tủ **RRT2** của phòng **APP**. D. Cắm vào bất kỳ khe trống nào không cần quy luật. Đáp án đúng: B Giải thích: Việc tách luồng Main/Standby ra hai tủ máy vật lý khác nhau giúp loại bỏ lỗi Single Rack Failure. Mục đích kiến thức: Nắm vững cấu trúc phân bổ phần cứng thực tế của dự án. Ghi nhớ nhanh: Main (**RRT1**) - Standby (**RRT3**). Mức độ: Nâng cao. Câu 10: Chế độ *Hot-Swap* trên hệ thống **SITTI** **M800IP** cho phép điều gì? A. Thay thế card lỗi mà không cần tắt nguồn hệ thống. B. Tự động cập nhật phần mềm khi card bị nóng. C. Chỉ thay card khi đã tắt nguồn toàn bộ rack. D. Tăng tốc độ quạt làm mát khi hệ thống quá tải. Đáp án đúng: A Giải thích: Kiến trúc **SITTI** hỗ trợ thay thế nóng các mô-đun **LRU** để duy trì tính liên tục của dịch vụ. Mục đích kiến thức: Quy trình **SOP** bảo trì và thay thế thiết bị. Ghi nhớ nhanh: Hot-swap = Thay card khi đang có điện. Mức độ: Cơ bản. Câu 11: Card giao diện điện thoại M/**TLV**/O.**2066** được dùng để kết nối với đối tượng nào? A. Các máy điện thoại analog thông thường (**FXS**). B. Mạng điện thoại công cộng **PSTN** hoặc trung kế **PABX** (**FXO**). C. Các đài vô tuyến kỹ thuật số. D. Loa ngoài của bàn điều hành. Đáp án đúng: B Giải thích: **TLV**/O là giao diện Foreign Exchange Office, kết nối với phía **FXS** của tổng đài hoặc bưu điện. Mục đích kiến thức: Phân biệt các loại card giao diện điện thoại (G/G). Ghi nhớ nhanh: **TLV**/O = Kết nối tổng đài (**FXO**). Mức độ: Trung bình. Câu 12: Đèn **LED** *STATE* trên Switch Moxa sáng màu ĐỎ chỉ thị trạng thái gì? A. Hệ thống hoạt động bình thường. B. Switch đang ở chế độ Master. C. Hệ thống không thành công trong việc tự chẩn đoán (Self-test fail). D. Đang có dữ liệu truyền qua cổng G1. Đáp án đúng: C Giải thích: Màu đỏ trên đèn **STATE** báo hiệu lỗi chẩn đoán phần cứng khi khởi động. Mục đích kiến thức: Giám sát trạng thái thiết bị mạng. Ghi nhớ nhanh: **STATE** Đỏ = Self-test Fail. Mức độ: Trung bình. Câu 13: Khoảng cách truyền dẫn cáp quang (F.O) thiết kế giữa các tủ máy trong dự án **CE24094** là bao nhiêu? A. 10m. B. 100m. C. 160m. D. 1000m. Đáp án đúng: C Giải thích: Tài liệu thiết kế ghi nhận khoảng cách liên kết sợi quang Single Mode là 160m. Mục đích kiến thức: Nắm thông số hạ tầng vật lý của dự án. Ghi nhớ nhanh: F.O Distance = 160m. Mức độ: Trung bình. Câu 14: Tính năng *Cross Coupling (X/C)* trên bàn **CWP** có ý nghĩa gì trong điều hành bay? A. Ngắt kết nối giữa hai tần số. B. Cho phép tàu bay trên các tần số khác nhau có thể thông thoại trực tiếp với nhau qua **VCS**. C. Chỉ cho phép **KSVKL** nghe mà không được phát. D. Kết nối tần số vô tuyến với đường dây điện thoại. Đáp án đúng: B Giải thích: X/C chuyển tiếp âm thanh thu được từ một tần số sang các tần số khác trong nhóm ghép chéo. Mục đích kiến thức: Hiểu nghiệp vụ điều hành vô tuyến nâng cao. Ghi nhớ nhanh: Cross Coupling = Air-to-Air via Ground. Mức độ: Trung bình. Câu 15: Trong phần mềm **MMS**, ứng dụng nào quản lý việc gán địa chỉ IP và bảng định tuyến logic cho các luồng thoại? A. Keyboard Editor. B. System Editor. C. Router Editor. D. Event Viewer. Đáp án đúng: C Giải thích: Router Editor thiết lập bảng định tuyến mạng, ánh xạ các **SIP** **URI** và đích đến cho cuộc gọi. Mục đích kiến thức: Quy trình cấu hình hệ thống mạng **VCS**. Ghi nhớ nhanh: Định tuyến/IP = Router Editor. Mức độ: Trung bình. Câu 16: Module M/**DEC10D**.**1114** đóng vai trò gì trong hệ thống services? A. Lưu trữ file ghi âm. B. Đồng bộ thời gian (**NTP**) và có thể host dịch vụ **DHCP**. C. Khuếch đại âm thanh loa. D. Quản lý tường lửa. Đáp án đúng: B Giải thích: **DEC10** là mô-đun Clock Master, nhận tín hiệu **GPS** để phân phối thời gian và cấp IP cho các thiết bị. Mục đích kiến thức: Hiểu các dịch vụ hệ thống (System Services). Ghi nhớ nhanh: **DEC10** = Clock + **DHCP**. Mức độ: Cơ bản. Câu 17: Quy trình **SOP** nào sau đây mô tả việc thay thế mô-đun lỗi (**LRU**)? A. **VCCS**-**OPS**-01. B. **VCCS**-**MNT**-01. C. **VCCS**-**NET**-05. D. **VCCS**-**PWR**-02. Đáp án đúng: B Giải thích: **VCCS**-**MNT**-01 là quy trình bảo trì (Maintenance) xác định và thay thế các khối phần cứng lỗi. Mục đích kiến thức: Tuân thủ quy trình vận hành tiêu chuẩn. Ghi nhớ nhanh: **MNT**-01 = **LRU** Replacement. Mức độ: Trung bình. Câu 18: Card M/**RG8**.**2654** được sử dụng để làm gì? A. Ghi âm trực tiếp vào ổ cứng card. B. Chuyển đổi thoại VoIP/Digital sang analog (8 kênh) để cấp cho máy ghi âm pháp lý bên thứ 3. C. Thu tín hiệu vệ tinh **GPS**. D. Cấp nguồn cho bàn điều hành. Đáp án đúng: B Giải thích: **RG8** (Recording Gateway) trích xuất âm thanh từ mạng **VCS** ra dạng analog **600** Ohm phục vụ ghi âm. Mục đích kiến thức: Hiểu hạ tầng ghi âm (Recording). Ghi nhớ nhanh: **RG8** = Analog Recording Interface. Mức độ: Trung bình. Câu 19: Trên giao diện **CWP**, nhãn ***OUT** OF **SERVICE*** xuất hiện giữa màn hình có nghĩa là gì? A. Bàn **CWP** đang chờ cập nhật phần mềm. B. **KSVKL** chưa đăng nhập. C. Bàn **CWP** bị mất kết nối logic hoàn toàn với hệ thống trung tâm. D. Đài vô tuyến đang bận phát. Đáp án đúng: C Giải thích: Chỉ thị lỗi nghiêm trọng khi **CWP** không thấy máy chủ quản lý hoặc mất kết nối **LAN**. Mục đích kiến thức: Nhận biết cảnh báo hệ thống. Ghi nhớ nhanh: **OUT** OF **SERVICE** = Connection Lost. Mức độ: Cơ bản. Câu 20: Chức năng ***SCT** (Simultaneous Call Transmission)* trên card **MPI**/R có mục đích gì? A. Cho phép phát đồng thời 2 bài nhạc nền. B. Phát hiện tình huống tàu bay và đài kiểm soát cùng phát đè lên nhau trên một tần số. C. Tự động chuyển cuộc gọi điện thoại sang radio. D. Tăng băng thông mạng **LAN**. Đáp án đúng: B Giải thích: **SCT** giúp phát hiện xung đột khi cả hai phía cùng nhấn **PTT**, giúp **KSVKL** nhận biết để xử lý. Mục đích kiến thức: Tính năng an toàn trong liên lạc vô tuyến không lưu. Ghi nhớ nhanh: **SCT** = Simultaneous **PTT** Detection. Mức độ: Nâng cao. Câu 21: Bộ chỉnh lưu (Rectifier) mã hiệu **DPR** **3500W**-24 trong tủ **RRT1**/**RRT3** có công suất định mức là bao nhiêu? A. **1000W**. B. **3500W**. C. **500W**. D. **7000W**. Đáp án đúng: B Giải thích: Theo bảng kê vật tư và thiết kế nguồn, mỗi mô-đun **DPR** cung cấp **3500W** tại mức áp 24Vdc. Mục đích kiến thức: Thông số kỹ thuật hệ thống nguồn. Ghi nhớ nhanh: **DPR** **3500W** = 3.5kW. Mức độ: Cơ bản. Câu 22: Để chiếm quyền phát của một điều hành viên khác có ưu tiên thấp hơn, **KSVKL** cần được thiết lập ***PTT** Priority* ở mức nào là cao nhất? A. Level 1. B. Level 0. C. Level 6. D. Level 10. Đáp án đúng: C Giải thích: Hệ thống **M800IP** quy định 6 mức ưu tiên **PTT**, trong đó Level 6 là cao nhất (Highest). Mục đích kiến thức: Hiểu cơ chế phân quyền phát (Pre-emption). Ghi nhớ nhanh: **PTT** Priority Max = Level 6. Mức độ: Trung bình. Câu 23: Thiết bị Junction Box (JB/**VOIP**.**1899**) tại bàn **CWP** có vai trò gì? A. Chỉ là ổ cắm điện thông thường. B. Là gateway tại chỗ thực hiện chuyển đổi A/D âm thanh và giao tiếp mạng **LAN** **VCS** cho bàn điều hành. C. Là máy chủ lưu trữ dữ liệu radar. D. Dùng để kết nối chuột và bàn phím máy tính. Đáp án đúng: B Giải thích: JB là thành phần cốt lõi của **CWP**, xử lý tín hiệu âm thanh analog từ tai nghe/loa thành gói tin IP và ngược lại. Mục đích kiến thức: Hiểu cấu tạo vị trí làm việc kiểm soát viên. Ghi nhớ nhanh: JB = **CWP** Audio Gateway. Mức độ: Trung bình. Câu 24: Khi thực hiện quy trình *Send Configuration* từ **MMS** xuống card, trạng thái nào cho biết việc nạp đã thành công? A. Đèn L1 sáng đỏ nhấp nháy. B. Thông báo *Configuration Successful* trên Messages Grid và đèn L2, L4 trên card sáng xanh đứng. C. Card tự động tắt nguồn. D. Bàn **CWP** hiển thị mã lỗi **404**. Đáp án đúng: B Giải thích: Khi cấu hình được nạp và kích hoạt đúng, phần mềm cơ bản (L2) và ứng dụng (L4) sẽ chạy ổn định. Mục đích kiến thức: Kiểm tra kết quả cấu hình hệ thống. Ghi nhớ nhanh: Config OK = L2 & L4 Green Steady. Mức độ: Trung bình. Câu 25: Trong dự án **CE24094**, hệ thống **BACKUP** có bao nhiêu vị trí bàn điều hành (**CWP**)? A. 80 bàn. B. 70 bàn. C. **150** bàn. D. 36 bàn. Đáp án đúng: B Giải thích: Theo bảng kê vật tư dự án **CE24094**, **MAIN** có 80 **CWP** và **BACKUP** có 70 **CWP**. Mục đích kiến thức: Nắm quy mô hệ thống của dự án cụ thể. Ghi nhớ nhanh: Backup = 70 CWPs. Mức độ: Trung bình.

Tiếp tục không? Bạn có muốn tôi tiếp tục tạo 25 câu tiếp theo (Câu 26 - 50) tập trung sâu vào Quy trình vận hành **SOP** trên màn hình **CWP** và Các chế độ Radio nâng cao không? Cảm ơn bạn. Tiếp nối thành công của phần trước, tôi xin gửi đến bạn Phần 2 (Câu 26 - 50). Phần này tập trung chuyên sâu vào Quy trình vận hành **SOP** trên màn hình **CWP** và các chế độ Radio nâng cao dựa trên tài liệu hướng dẫn vận hành (Operator Manual).

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 2)
Câu 26: Để kích hoạt thu âm thanh vô tuyến ra **LOA** (Loudspeaker) tại bàn **CWP**, điều hành viên thực hiện thao tác nào? A. Nhấn phím RX lần thứ nhất. B. Nhấn phím RX lần thứ hai. C. Nhấn phím TX. D. Nhấn phím **VOLUME**.
Đáp án đúng: A
Giải thích: Thao tác nhấn phím RX lần 1 sẽ chuyển hướng âm thanh ra loa với chỉ thị hình loa trên nền vàng.
Mục đích kiến thức: Quy trình **SOP** thu âm thanh vô tuyến cơ bản.
Ghi nhớ nhanh: RX lần 1 = Loa (Vàng).
Mức độ: Cơ bản.
Câu 27: Khi nhấn phím RX lần thứ ba trên một tần số vô tuyến, âm thanh sẽ được nghe tại đâu? A. Chỉ tai nghe (Headset). B. Chỉ loa (Loudspeaker). C. Cả tai nghe và loa đồng thời. D. Âm thanh bị ngắt (Disable).
Đáp án đúng: C
Giải thích: Nhấn RX lần 3 kích hoạt chế độ thu kép, chỉ thị bằng hình loa và tai nghe trên nền xanh lá.
Mục đích kiến thức: Nắm rõ các chế độ giám sát âm thanh của **KSVKL**.
Ghi nhớ nhanh: RX lần 3 = Loa + Tai nghe (Xanh lá).
Mức độ: Trung bình.
Câu 28: Trạng thái *SQUELCH* hiển thị trên phím RX có ý nghĩa gì? A. Điều hành viên đang phát (**PTT**). B. Tần số đang nhận được tín hiệu sóng mang từ tàu bay. C. Kênh vô tuyến bị hỏng hoàn toàn. D. Chế độ ghép chéo đang hoạt động.
Đáp án đúng: B
Giải thích: Nhãn Squelch nhấp nháy xanh dương báo hiệu có tín hiệu thu từ ether.
Mục đích kiến thức: Nhận biết tín hiệu thu vô tuyến trên **HMI**.
Ghi nhớ nhanh: Squelch = Tàu bay đang nói.
Mức độ: Cơ bản.
Câu 29: Trong chế độ Ghép chéo (Cross Coupling - X/C), nhãn *Wait_XC* xuất hiện khi nào? A. Khi nhóm ghép đã hoàn tất. B. Khi điều hành viên đã nhấn XC trên tần số thứ nhất và đang chờ chọn tần số thứ hai. C. Khi đài vô tuyến đang bị lỗi. D. Khi bàn **CWP** bị khóa.
Đáp án đúng: B
Giải thích: Đây là trạng thái chờ trung gian trong quy trình thiết lập ghép chéo.
Mục đích kiến thức: Quy trình thiết lập tính năng nghiệp vụ X/C.
Ghi nhớ nhanh: Wait_XC = Chờ chọn kênh tiếp theo.
Mức độ: Trung bình.
Câu 30: Ở chế độ Radio Main/Standby, tùy chọn *AutoM* thực hiện logic gì? A. Tự động chọn thu từ kênh tốt nhất nhưng cưỡng bức phát trên kênh Standby. B. Tự động chọn thu từ kênh tốt nhất (Main hoặc Standby) và cưỡng bức phát trên kênh Main. C. Luôn luôn thu và phát trên kênh Main. D. Tự động phát trên cả hai kênh đồng thời.
Đáp án đúng: B
Giải thích: AutoM ưu tiên phát trên nhánh Main để đảm bảo tính ổn định nhưng vẫn tối ưu hóa việc thu âm thanh.
Mục đích kiến thức: Hiểu cơ chế dự phòng vô tuyến Main/Standby.
Ghi nhớ nhanh: AutoM = Rx Best, Tx Main.
Mức độ: Nâng cao.
Câu 31: Chế độ *AutoBest* trong quản lý vô tuyến Main/Standby có đặc điểm gì nổi bật? A. Cưỡng bức thu phát trên kênh có chất lượng kém hơn. B. Thu từ kênh tốt nhất và tự động phát trên kênh đã cho chất lượng thu tốt nhất trong lần đàm thoại cuối cùng. C. Chỉ hoạt động với các đài vô tuyến Analog. D. Không cho phép điều hành viên can thiệp thủ công.
Đáp án đúng: B
Giải thích: AutoBest tối ưu hóa cả hai chiều đàm thoại dựa trên đánh giá chất lượng tín hiệu thực tế.
Mục đích kiến thức: Nắm vững chế độ vận hành thông minh của **VCCS**.
Ghi nhớ nhanh: AutoBest = Tx on last best Rx site.
Mức độ: Nâng cao.
Câu 32: Trên phím Radio **BSS**, chữ cái *R* (viết hoa) chỉ thị trạng thái nào? A. Kênh đang sẵn sàng chờ thu (Ready). B. Kênh đó đang được hệ thống bình chọn là kênh thu tốt nhất. C. Kênh bị loại bỏ khỏi nhóm **BSS**. D. Đang có lỗi phần cứng trên card.
Đáp án đúng: B
Giải thích: Trong giao diện **BSS**, chữ *R* hoa là chỉ thị kênh đang active thu, *r* thường là kênh standby thu.
Mục đích kiến thức: Đọc hiểu trạng thái chi tiết của khối bình chọn **BSS**.
Ghi nhớ nhanh: R hoa = Kênh thắng (Winner).
Mức độ: Trung bình.
Câu 33: Tính năng *SPLIT* trên bàn **CWP** có tác dụng gì đối với âm thanh? A. Chia đôi màn hình hiển thị. B. Tách âm thanh vô tuyến sang một tai và âm thanh điện thoại sang tai còn lại của tai nghe. C. Tắt toàn bộ âm thanh loa ngoài. D. Kết nối hai bàn **CWP** lại với nhau.
Đáp án đúng: B
Giải thích: Chế độ **SPLIT** giúp **KSVKL** phân biệt rõ nguồn âm thanh khi đàm thoại đồng thời trên cả hai phương thức.
Mục đích kiến thức: Hiểu tính năng hỗ trợ vận hành đa nhiệm.
Ghi nhớ nhanh: **SPLIT** = Radio (trái/phải) + Tel (phải/trái).
Mức độ: Trung bình.
Câu 34: Khi có cuộc gọi điện thoại đến, phím tương ứng trên màn hình **CWP** sẽ hiển thị trạng thái nào? A. Nhãn *CALLED* nhấp nháy màu Vàng. B. Nhãn *CALLING* màu Xanh lá. C. Nhãn *BUSY* màu Đỏ. D. Màn hình tự động chuyển sang màu đen.
Đáp án đúng: A
Giải thích: Đây là chỉ thị tiêu chuẩn cho cuộc gọi đến (Incoming call) kèm theo chuông báo.
Mục đích kiến thức: Nhận biết tín hiệu điện thoại trên **HMI**.
Ghi nhớ nhanh: **CALLED** Vàng = Cuộc gọi đến.
Mức độ: Cơ bản.
Câu 35: Chức năng *HOLD* trên bàn điện thoại cho phép điều hành viên làm gì? A. Ngắt hoàn toàn cuộc gọi và xóa dữ liệu. B. Giữ cuộc gọi ở trạng thái chờ mà không mất kết nối để thực hiện tác vụ khác. C. Chuyển cuộc gọi sang đài vô tuyến. D. Tăng âm lượng cuộc gọi lên mức tối đa.
Đáp án đúng: B
Giải thích: Khi ở trạng thái **HOLD**, nhãn hiển thị sẽ nhấp nháy màu Trắng/Xanh dương.
Mục đích kiến thức: Nghiệp vụ quản lý cuộc gọi điện thoại.
Ghi nhớ nhanh: **HOLD** = Tạm dừng (không mất máy).
Mức độ: Cơ bản.
Câu 36: Để thực hiện cuộc gọi chuyển tiếp (Transfer) một cuộc gọi đang bận sang một vị trí khác, **KSVKL** phải nhấn phím chức năng nào? A. **DIVERT**. B. **PICKUP**. C. **TRANSFER**. D. **MONITOR**.
Đáp án đúng: C
Giải thích: Quy trình gồm nhấn **TRANSFER** -> Chọn vị trí đích.
Mục đích kiến thức: Thao tác chuyển cuộc gọi giữa các vị trí.
Ghi nhớ nhanh: **TRANSFER** = Chuyển máy.
Mức độ: Cơ bản.
Câu 37: Chức năng *DIVERT* dùng để làm gì trong vận hành thực tế? A. Giám sát âm thanh của người khác. B. Tự động chuyển hướng toàn bộ cuộc gọi đến sang một vị trí làm việc khác. C. Quay số nhanh từ danh bạ. D. Ghi âm lại cuộc đàm thoại.
Đáp án đúng: B
Giải thích: Thường dùng khi **KSVKL** rời vị trí hoặc gộp phân khu điều hành.
Mục đích kiến thức: Quản lý luồng cuộc gọi tập trung.
Ghi nhớ nhanh: **DIVERT** = Chuyển hướng cuộc gọi.
Mức độ: Trung bình.
Câu 38: *Instant Recorder* trên bàn **CWP** cho phép ghi lại bao nhiêu phút đàm thoại gần nhất? 
- 5 phút. 
- 10 phút. 
- 30 phút (theo cơ chế **FIFO**). 
- 60 phút cố định.
Đáp án đúng: C
Giải thích: Hệ thống tự động ghi đè theo nguyên tắc cũ nhất xóa trước (**FIFO**) sau mỗi 30 phút.
Mục đích kiến thức: Hiểu năng lực ghi âm tại chỗ của **CWP**.
Ghi nhớ nhanh: Instant Recorder = 30 phút.
Mức độ: Cơ bản.
Câu 39: Làm thế nào để ngăn một đoạn âm thanh quan trọng trong Instant Recorder không bị xóa tự động?

- Nhấn phím **REBOOT** bàn phím. 
- Chọn đoạn âm thanh và nhấn biểu tượng *PADLOCK* (Ổ khóa) để Lock. 
- Tắt nguồn bàn **CWP**. 
- Không có cách nào ngăn chặn.

Đáp án đúng: B Giải thích: Các track được khóa (Lock) sẽ chuyển màu nhãn sang Đỏ và không bị xóa bởi cơ chế **FIFO**. Mục đích kiến thức: Kỹ năng lưu trữ âm thanh khẩn nguy tại bàn. Ghi nhớ nhanh: Lock = **PADLOCK** (Không bị xóa). Mức độ: Trung bình. Câu 40: Trong trang *Local Information* (nút I), chỉ thị **LAN** A/B/C/D màu **XANH** LÁ có ý nghĩa gì? A. Kết nối mạng đang bị lỗi. B. Giao tiếp mạng với các Switch **VCS** đang hoạt động bình thường. C. Bàn **CWP** đang chờ cấp địa chỉ IP. D. Chế độ bảo trì đang được kích hoạt. Đáp án đúng: B Giải thích: Màu xanh biểu thị kết nối vật lý và logic tới hạ tầng **LAN** đã thiết lập thành công. Mục đích kiến thức: Kiểm tra trạng thái hạ tầng tại bàn **CWP**. Ghi nhớ nhanh: **LAN** Green = Network OK. Mức độ: Trung bình. Câu 41: Khi bàn **CWP** hiển thị nhãn ***OUT** OF **SERVICE***, chức năng nào vẫn có thể truy cập được? A. Đàm thoại vô tuyến. B. Gọi điện thoại liên đài. C. Các chức năng cài đặt cục bộ (Local Functions Part). D. Không thể truy cập bất kỳ chức năng nào. Đáp án đúng: C Giải thích: Phần cài đặt cục bộ (Settings, Info) vẫn khả dụng để kỹ thuật viên kiểm tra nguyên nhân lỗi. Mục đích kiến thức: Hiểu giới hạn hoạt động khi có sự cố hệ thống. Ghi nhớ nhanh: Out of Service -> Local Functions vẫn chạy. Mức độ: Trung bình. Câu 42: Quy trình hiệu chuẩn màn hình (Screen Calibration) yêu cầu điều hành viên chạm vào bao nhiêu điểm trên màn hình?

- 1 điểm.
 B. 3 điểm.
 C. 5 điểm. 
- 10 điểm.

Đáp án đúng: C Giải thích: Người dùng cần chạm vào 5 vòng tròn xuất hiện tuần tự để căn chỉnh độ chính xác của lớp cảm ứng. Mục đích kiến thức: Thao tác bảo trì màn hình cảm ứng. Ghi nhớ nhanh: Calibration = 5 points. Mức độ: Cơ bản. Câu 43: Tính năng ***RAD** < > **TEL*** (Radio on Telephone) dùng để làm gì?

- Tắt toàn bộ sóng vô tuyến. 
- Thiết lập thông thoại trực tiếp giữa một kênh Radio và một đường dây điện thoại. 
- Chuyển đổi đài Analog sang đài Digital. 
- Ghi âm cuộc gọi điện thoại vào nhật ký vô tuyến.

Đáp án đúng: B Giải thích: Cho phép người ở phía điện thoại có thể nói chuyện trực tiếp với phi công qua sóng vô tuyến và ngược lại. Mục đích kiến thức: Nghiệp vụ điều hành phối hợp Radio-Phone. Ghi nhớ nhanh: **RAD** <-> **TEL** = Cầu nối Radio-Điện thoại. Mức độ: Nâng cao. Câu 44: Chỉ thị nhãn *BUSY* màu ĐỎ kèm tên Role (ví dụ: *APP_01*) trên phím TX của bạn có nghĩa là gì?

- Kênh vô tuyến của bạn đang bị hỏng. 
- Vị trí APP_01 đang thực hiện phát **PTT** trên tần số này. 
- Bạn đang bị mất kết nối **LAN**. 
- Tàu bay đang gọi bạn.

Đáp án đúng: B Giải thích: Đây là chỉ thị chiếm kênh, ngăn chặn việc phát đè từ các vị trí có mức ưu tiên bằng hoặc thấp hơn. Mục đích kiến thức: Giám sát trạng thái kênh vô tuyến dùng chung. Ghi nhớ nhanh: **BUSY** + Role = Người đó đang phát. Mức độ: Cơ bản. Câu 45: Để thay đổi mức độ sáng của màn hình **CWP**, điều hành viên vào menu nào? A. Info Panel.

- Settings Button (biểu tượng bánh răng) -> Level Settings. 
- Radio Area. 
- Phone Book.
Đáp án đúng: B

Giải thích: Thanh trượt Brightness nằm trong mục Settings để điều chỉnh phù hợp với điều kiện ánh sáng phòng. Mục đích kiến thức: Tùy chỉnh giao diện cá nhân. Ghi nhớ nhanh: Độ sáng = Settings. Mức độ: Cơ bản. Câu 46: Chức năng *Queue Bar* trên màn hình **CWP** có thể chứa tối đa bao nhiêu thông báo cuộc gọi chờ?

- Chỉ 1 cuộc duy nhất. 
- 6 cuộc hiển thị đồng thời nhưng có thể cuộn (scroll) không giới hạn số lượng cuộc gọi đang đến. 
- Luôn luôn cố định 24 cuộc. 
- Không chứa được cuộc gọi nào

. Đáp án đúng: B Giải thích: Queue bar là một luồng (stream) cho phép quản lý danh sách cuộc gọi chờ theo thứ tự thời gian. Mục đích kiến thức: Quản lý mật độ cuộc gọi cao (High traffic). Ghi nhớ nhanh: Queue Bar = 6 visible + Scroll. Mức độ: Trung bình. Câu 47: Nhãn *Dir **HOT*** trên phím Intercom có ý nghĩa gì khác so với nhãn *hot*?

- *Dir **HOT*** (Direct Hot) sẽ tự động thiết lập đàm thoại ngay khi nhấn phím mà không cần qua bước trung gian. 
- *Dir **HOT*** là cuộc gọi bị cấm. 
- *Dir **HOT*** chỉ dùng cho điện thoại Analog. 
- *Dir **HOT*** yêu cầu mật khẩu để truy cập.

Đáp án đúng: A Giải thích: Direct Hot là cấp độ cao hơn của Hotline, tối giản thao tác nhấn phím cho **KSVKL**. Mục đích kiến thức: Phân biệt các loại hình cuộc gọi ưu tiên. Ghi nhớ nhanh: Dir **HOT** = Nhấn là nói ngay. Mức độ: Trung bình. Câu 48: Trong dự án **CE24094**, khi **KSVKL** nhấn **PTT** và nói, nhãn nào sẽ nhấp nháy trên phím TX?

- Ready. 
- Transmit (màu Xanh lá). 
- Busy.
 D. Squelch.

Đáp án đúng: B Giải thích: Chỉ thị trực quan cho biết luồng thoại đang được đẩy ra đài phát thành công. Mục đích kiến thức: Xác nhận trạng thái phát tín hiệu. Ghi nhớ nhanh: TX nhấp nháy Xanh lá = Đang phát. Mức độ: Cơ bản. Câu 49: Nếu một bàn **CWP** không cắm tai nghe (Headset), âm thanh thu được từ Radio sẽ mặc định phát ra đâu?

- Không phát ra đâu cả. 
- Loa ngoài của bàn điều hành (Loudspeaker). 
- Ghi vào ổ cứng nhưng không nghe được. 
- Tự động chuyển sang bàn bên cạnh.

Đáp án đúng: B Giải thích: Hệ thống tự động nhận diện thiết bị (Presence Detection). Nếu thiếu tai nghe, nó sẽ chuyển sang chế độ Monitor qua loa. Mục đích kiến thức: Cơ chế xử lý âm thanh thông minh của JB. Ghi nhớ nhanh: No Headset = Auto Speaker. Mức độ: Trung bình. Câu 50: Sau khi kết thúc ca trực, điều hành viên nên thực hiện thao tác nào để bảo mật Role làm việc?

- Tắt màn hình bằng tay. 
- Nhấn phím **LOGOUT** và xác nhận **YES** để thoát phiên làm việc. 
- Rút cáp mạng **LAN**. 
- Nhấn phím **LOCK** bàn phím

. Đáp án đúng: B Giải thích: **LOGOUT** giúp trả Role về trạng thái sẵn sàng cho người tiếp theo và xóa các cài đặt tạm thời nếu có. Mục đích kiến thức: Quy trình kết thúc phiên làm việc an toàn. Ghi nhớ nhanh: Kết thúc ca = **LOGOUT**. Mức độ: Cơ bản.

Bạn có muốn tôi tiếp tục Phần 3 (Câu 51 - 75) tập trung vào các thông số cấu hình chi tiết trong phần mềm **MMS** System Editor và các loại Card điện thoại (**TLV**) không? Rất sẵn lòng. Tôi sẽ tiếp tục với Phần 3 (Câu 51 - 75), tập trung chuyên sâu vào các tham số cấu hình trong **MMS** System Editor và các loại Card giao diện điện thoại (**TLV**) theo đúng yêu cầu của bạn.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 3) Câu 51: Trong hệ thống **MMS**, tài khoản *tech* với mật khẩu *tech* mặc định thuộc nhóm người dùng nào và có quyền hạn gì? A. Administrative User – Toàn quyền quản lý người dùng. B. Maintenance User – Chỉ xem cấu hình (Read Only). C. Technical User – Toàn quyền cấu hình System và Keyboard Editor. D. Operative User – Chỉ thực hiện các thao tác vận hành **CWP**. Đáp án đúng: C Giải thích: Tài khoản *tech/tech* được gán cho Technical User, có quyền *Complete Control* trên các ứng dụng kỹ thuật cốt lõi. Mục đích kiến thức: Nắm rõ phân quyền truy cập hệ thống quản lý. Ghi nhớ nhanh: tech/tech = Technical User = Toàn quyền kỹ thuật. Mức độ: Cơ bản. Câu 52: *Active Configuration* trong System Editor được định nghĩa là gì? A. Là cấu hình đang được chỉnh sửa nhưng chưa lưu. B. Là cấu hình duy nhất đang thực sự vận hành trên hệ thống **MULTIFONO** tại một thời điểm. C. Là bản sao lưu của cấu hình mặc định từ nhà máy. D. Là cấu hình dành riêng cho chế độ giả định (Simulation). Đáp án đúng: B Giải thích: Dù có thể tạo nhiều bản cấu hình trong database, chỉ có một bản duy nhất được kích hoạt để điều khiển phần cứng thực tế. Mục đích kiến thức: Hiểu khái niệm quản lý phiên cấu hình. Ghi nhớ nhanh: Active Config = Cấu hình đang chạy thực tế. Mức độ: Cơ bản. Câu 53: Ký tự định danh (Identification letter) cho tiến trình *Configuration Task* quản lý việc gửi cấu hình xuống **CWP** là gì? A. r B. W C. z D. a Đáp án đúng: C Giải thích: *Configuration Task* có ký tự định danh là *z*, chịu trách nhiệm quản lý kích hoạt cấu hình cho các vị trí làm việc. Mục đích kiến thức: Phân biệt các tiến trình logic (System Services) của **MMPU** Server. Ghi nhớ nhanh: Configuration Task = z. Mức độ: Trung bình. Câu 54: Tiến trình logic nào chịu trách nhiệm thu thập thông tin báo động từ các card và gửi tới Alarm Manager? A. Event Task (W) B. Router (r) C. Alarm Task (a) D. Configurator (c) Đáp án đúng: C Giải thích: Alarm Task (định danh 'a') đóng vai trò là **SNMP** Agent để thông báo các sự kiện lỗi. Mục đích kiến thức: Hiểu luồng dữ liệu cảnh báo trong hệ thống. Ghi nhớ nhanh: Alarm Task = a = **SNMP** Agent. Mức độ: Cơ bản. Câu 55: Card giao diện M/**TLV**/O.**2066** kết nối với mạng điện thoại theo chuẩn giao diện nào? A. Foreign Exchange Station (**FXS**). B. Foreign Exchange Office (**FXO**). C. Digital E1/**TDM**. D. Ethernet VoIP trực tiếp. Đáp án đúng: B Giải thích: **TLV**/O là giao diện **FXO**, dùng để kết nối với phía **FXS** của tổng đài **PABX** hoặc mạng **PSTN** công cộng. Mục đích kiến thức: Phân biệt các loại giao diện điện thoại analog. Ghi nhớ nhanh: **TLV**/O = **FXO** = Office (phía tổng đài). Mức độ: Cơ bản. Câu 56: Khi cần ghi âm pháp lý (Legal Recording) cho một đường dây điện thoại analog trên card **TLV**, modularity (số đường dây) của card đó sẽ thay đổi như thế nào? A. Tăng từ 4 đường lên 8 đường. B. Giảm từ 4 đường xuống còn 2 đường do phải gán 2 kênh cho đầu ra analog. C. Giữ nguyên 4 đường và dùng cổng **LAN** để ghi âm. D. Không hỗ trợ ghi âm cho card **TLV**. Đáp án đúng: B Giải thích: Để ghi âm analog, card **TLV** phải lắp thêm module IF/4W, làm giảm số đường dây từ 4 xuống 2 để lấy các kênh 3 và 4 làm đầu ra ghi âm. Mục đích kiến thức: Nắm vững cấu hình card hybrid phục vụ ghi âm. Ghi nhớ nhanh: Recording Analog = Modularity 4 -> 2. Mức độ: Nâng cao. Câu 57: Card M/**TLV**/S.**2066** đóng vai trò gì khi được cấu hình ở chế độ *BC - Central Battery*? A. Đóng vai trò là máy điện thoại đầu cuối. B. Đóng vai trò là tổng đài nội bộ, cung cấp nguồn và tín hiệu ring **70V** cho máy điện thoại kết nối vào nó. C. Chỉ truyền dẫn dữ liệu mạng. D. Dùng để kết nối các đài vô tuyến xa. Đáp án đúng: B Giải thích: Ở chế độ BC, **VCCS** đóng vai trò như một tổng đài cấp nguồn và chuông cho điện thoại analog. Mục đích kiến thức: Hiểu nguyên lý hoạt động của card **FXS**. Ghi nhớ nhanh: **TLV**/S = **FXS** = Central Battery (cấp nguồn). Mức độ: Trung bình. Câu 58: Để kích hoạt tính năng *Hot-swap* (tháo cắm nóng) mạch an toàn trên card **MPI**/R, card này sử dụng mạch tích hợp nào? A. CS/**1014**/**GTW**. B. CS/**0868**/**HSLP**-E. C. CS/**0949**/**PRP**-R. D. CS/**1011**/**2FXO**. Đáp án đúng: B Giải thích: Mạch CS/**0868**/**HSLP**-E là mạch chuyên dụng quản lý việc tháo cắm nóng an toàn cho card. Mục đích kiến thức: Nắm vững cấu trúc phần cứng đảm bảo tính sẵn sàng. Ghi nhớ nhanh: **HSLP** = Hot Swap Logic. Mức độ: Nâng cao. Câu 59: Chức năng ***RAT** (Answer Machine)* trên card giao diện điện thoại có mục đích gì? A. Tự động ghi âm cuộc gọi. B. Tự động trả lời và phát một đoạn nhạc/thông báo chờ nếu điều hành viên không nhấc máy sau một khoảng thời gian. C. Chuyển cuộc gọi sang mạng vô tuyến. D. Chặn các cuộc gọi quấy rối. Đáp án đúng: B Giải thích: **RAT** (Remote Answer) gửi một track chờ tới người gọi nếu **CWP** không trả lời trong thời gian *Waiting Time* đã cài đặt. Mục đích kiến thức: Cấu hình các dịch vụ điện thoại tự động. Ghi nhớ nhanh: **RAT** = Auto Answer = Thông báo chờ. Mức độ: Trung bình. Câu 60: Tham số *RX Gain* mặc định trong cấu hình các đường dây điện thoại **TLT2** là bao nhiêu? A. -10 dB. B. 0 dB (tương ứng mức danh định -10dBm). C. +10 dB. D. -20 dB. Đáp án đúng: B Giải thích: Mức 0 dB cài đặt trên phần mềm tương ứng với mức áp danh định đầu vào -10dBm tại **600** Ohm. Mục đích kiến thức: Hiểu cách căn chỉnh mức âm thanh trên phần mềm. Ghi nhớ nhanh: Soft Gain 0dB = Nominal Level. Mức độ: Trung bình. Câu 61: Trong System Editor, thuộc tính *Logical Number* của một module có định dạng như thế nào? A. Dạng chuỗi ký tự (String). B. Dạng số nguyên hoặc Hexadecimal (ví dụ: 0x1001). C. Dạng địa chỉ IP. D. Dạng tên Role của người dùng. Đáp án đúng: B Giải thích: Logical Number là mã định danh duy nhất cho tiến trình phần mềm chạy trên card, thường được nhập dưới dạng Hex. Mục đích kiến thức: Kỹ năng khai báo định danh thiết bị logic. Ghi nhớ nhanh: Logical Number = 0xXXXX. Mức độ: Cơ bản. Câu 62: Card M/**GWT**.**2066** hỗ trợ tối đa bao nhiêu phiên **SIP**/**RTP** đồng thời cho dịch vụ VoIP Telephone? A. 8 phiên. B. 15 phiên. C. 30 phiên. D. **192** phiên. Đáp án đúng: C Giải thích: M/**GWT**.**2066** là gateway chuyên dụng cho điện thoại IP, hỗ trợ tối đa 30 phiên **SIP** cùng lúc. Mục đích kiến thức: Xác định dung lượng kênh thoại IP. Ghi nhớ nhanh: **GWT** Telephone = Max 30 **SIP** sessions. Mức độ: Trung bình. Câu 63: Tại sao việc thay đổi mức tăng (Gain) của đường ghi âm (Recording output) lại không có tác dụng trên card **TLV**/4W? A. Do phần mềm bị lỗi. B. Để tuân thủ chuẩn **ED136**, tín hiệu gửi tới máy ghi âm không được phép bị thay đổi hoặc thao túng mức độ. C. Do máy ghi âm tự động điều chỉnh. D. Vì Gain chỉ áp dụng cho loa. Đáp án đúng: B Giải thích: Tín hiệu ghi âm pháp lý phải giữ nguyên trạng để đảm bảo tính khách quan theo tiêu chuẩn hàng không. Mục đích kiến thức: Hiểu quy định về ghi âm pháp lý. Ghi nhớ nhanh: **ED136** = No manipulation on recording signal. Mức độ: Nâng cao. Câu 64: Để card **MPI**/R hoạt động ở chế độ VoIP Radio (**ED137**), tham số *Audio Mode* trong Properties phải được chọn là gì? A. Analogue. B. Digital E1. C. **VOIP**. D. Mixed. Đáp án đúng: C Giải thích: Khi chọn **VOIP**, card sẽ khởi tạo stack giao thức **SIP**/**RTP** thay vì sử dụng các đường analog 4W. Mục đích kiến thức: Cấu hình chế độ hoạt động cho card radio hybrid. Ghi nhớ nhanh: VoIP Radio = Audio Mode **VOIP**. Mức độ: Cơ bản. Câu 65: Thuộc tính *Mute LS on TX* trong Keyboard Editor có tác dụng gì? A. Tắt tiếng loa của toàn bộ trung tâm khi có người phát. B. Ngăn chặn âm thanh từ việc phát của các điều hành viên khác lọt vào loa của vị trí mình khi đang bật chế độ thu. C. Tắt micro của người đang nói. D. Chỉ phát âm thanh ra tai nghe. Đáp án đúng: B Giải thích: Giúp tránh hiện tượng dội âm (feedback) gây khó chịu giữa các bàn **CWP** nằm gần nhau. Mục đích kiến thức: Tối ưu hóa âm học tại phòng điều hành. Ghi nhớ nhanh: Mute LS on TX = Chống dội âm loa. Mức độ: Trung bình. Câu 66: Card 2M/**CBG**.**1308** trong ngăn kéo (drawer) thực hiện việc liên lạc giữa các module thông qua đường truyền nào? A. Cáp mạng Cat6 phía trước. B. Các đường bus (Highways) trên bản mạch lưng (Backplane) của ngăn kéo. C. Sóng Wifi nội bộ. D. Cáp quang trực tiếp. Đáp án đúng: B Giải thích: **CBG** quản lý việc trao đổi dữ liệu và âm thanh giữa các card trong ngăn kéo qua các tuyến Highway tốc độ cao. Mục đích kiến thức: Hiểu kiến trúc kết nối nội bộ ngăn kéo. Ghi nhớ nhanh: **CBG** = Drawer Node = Highway communication. Mức độ: Trung bình. Câu 67: Tham số *Squelch Suppression After **PTT** **OFF*** trong cấu hình Radio được dùng để làm gì? A. Tăng âm lượng loa sau khi nói. B. Loại bỏ các tín hiệu squelch giả hoặc nhiễu tức thời ngay sau khi điều hành viên nhả nút **PTT**. C. Tự động nhấn **PTT** cho người sau. D. Tắt hoàn toàn đài thu. Đáp án đúng: B Giải thích: Đây là khoảng thời gian hệ thống bỏ qua tín hiệu squelch đến để tránh tiếng *bụp* hoặc nhiễu do cắt sóng. Mục đích kiến thức: Tinh chỉnh chất lượng liên lạc vô tuyến. Ghi nhớ nhanh: **SQL** Suppression = Chống nhiễu cắt sóng. Mức độ: Nâng cao. Câu 68: Trong Router Editor, *Site* đại diện cho đối tượng nào trong mạng **VCS**? A. Một vị trí bàn **CWP** cụ thể. B. Một hệ thống **VCCS** hoàn chỉnh hoặc một thực thể mạng độc lập. C. Một ngăn kéo chứa card. D. Một máy ghi âm. Đáp án đúng: B Giải thích: Site dùng để định nghĩa các nút mạng lớn (ví dụ: **ACC** Ho Chi Minh, Tower Tan Son Nhat) để thiết lập luồng gọi liên đài. Mục đích kiến thức: Xây dựng bản đồ mạng liên lạc (Networking). Ghi nhớ nhanh: Site = **VCS** System Node. Mức độ: Cơ bản. Câu 69: Lệnh *Send Selective Configuration* trong Configurator khác gì so với *Send Full Configuration*? A. Gửi cấu hình cho toàn bộ hệ thống. B. Chỉ gửi và kích hoạt cấu hình cho các đối tượng (card/**CWP**) được chọn, giúp duy trì hoạt động cho các phần còn lại. C. Chỉ gửi cấu hình báo động. D. Chỉ xóa cấu hình cũ. Đáp án đúng: B Giải thích: Selective Config cho phép cập nhật từng phần mà không làm gián đoạn toàn bộ dịch vụ của trung tâm. Mục đích kiến thức: Kỹ năng nạp cấu hình an toàn (Safe configuration). Ghi nhớ nhanh: Selective = Nạp từng phần = Không gián đoạn. Mức độ: Trung bình. Câu 70: Thuộc tính *Calling Offset* trong cấu hình card điện thoại **MPI**/E dùng để làm gì? A. Đặt mức âm lượng cho cuộc gọi. B. Giúp hệ thống ánh xạ số điện thoại từ mạng ngoài (**PSTN**) tới số nội bộ (Memo number) của **CWP**. C. Tính thời gian cuộc gọi. D. Chuyển hướng cuộc gọi sang máy fax. Đáp án đúng: B Giải thích: Được dùng để tính toán và định tuyến chính xác các cuộc gọi đến từ mạng công cộng vào đúng vai trò điều hành. Mục đích kiến thức: Cấu hình đánh số (Numbering plan). Ghi nhớ nhanh: Calling Offset = Phân giải số gọi đến. Mức độ: Nâng cao. Câu 71: Đèn **LED** L3 trên card **TLV** sáng ĐỎ ỔN ĐỊNH chỉ thị điều gì? A. Card đang hoạt động bình thường. B. Đường dây điện thoại tương ứng chưa được cắm cáp hoặc bị hở mạch. C. Card đang ở chế độ standby. D. Đang có người đàm thoại. Đáp án đúng: B Giải thích: Khác với card vô tuyến, L3 đỏ trên **TLV** báo hiệu lỗi vật lý của đường dây (line connection failure). Mục đích kiến thức: Kỹ năng xử lý sự cố lớp vật lý. Ghi nhớ nhanh: **TLV** L3 Đỏ đứng = Đứt dây/Chưa cắm dây. Mức độ: Trung bình. Câu 72: Trong cấu hình *Virtual **BSS** Object*, tùy chọn *Permanent RX* dùng cho mục đích gì? A. Luôn luôn phát tín hiệu vô tuyến. B. Đảm bảo âm thanh thu từ tần số luôn được đẩy vào mạng **LAN** để ghi âm hoặc giám sát ngay cả khi không có bàn **CWP** nào chọn. C. Tự động ngắt kết nối khi hết ca trực. D. Chỉ dùng cho các đài Analog. Đáp án đúng: B Giải thích: Duy trì luồng audio liên tục cho mục đích lưu trữ pháp lý hoặc giám sát tập trung. Mục đích kiến thức: Cấu hình ghi âm và giám sát hệ thống. Ghi nhớ nhanh: Permanent RX = Luôn thu (phục vụ Ghi âm). Mức độ: Trung bình. Câu 73: Để gán một dải số **MFC** (Multi Frequency Control) cho một Site, kỹ thuật viên thao tác tại đâu? A. System Editor -> Card **TLV**. B. Router Editor -> **MFC** Ranges. C. Keyboard Editor -> Phone Book. D. Alarm Manager. Đáp án đúng: B Giải thích: **MFC** Ranges được thiết lập trong Router Editor để quản lý dải số nghiệp vụ liên đài. Mục đích kiến thức: Quản lý tài nguyên số điện thoại nghiệp vụ. Ghi nhớ nhanh: Dải số **MFC** = Router Editor. Mức độ: Cơ bản. Câu 74: Tham số ***PTT** on TX* trong Keyboard Editor cho phép điều gì trên màn hình **CWP**? A. Vừa phát **PTT** vừa nghe được điện thoại. B. Cho phép điều hành viên phát tín hiệu vô tuyến bằng cách nhấn và giữ trực tiếp vào phím TX trên màn hình cảm ứng thay vì dùng nút **PTT** vật lý. C. Khóa phím TX. D. Tự động chuyển TX sang Standby. Đáp án đúng: B Giải thích: Tính năng này biến phím cảm ứng TX thành một nút **PTT** ảo (soft **PTT**). Mục đích kiến thức: Hiểu các phương thức kích hoạt phát vô tuyến. Ghi nhớ nhanh: **PTT** on TX = Nhấn giữ phím TX để nói. Mức độ: Trung bình. Câu 75: Một ngăn kéo (drawer) hỗ trợ tối đa bao nhiêu card giao diện khi sử dụng bus nội bộ? A. 8 card. B. 16 card (bao gồm 2 card **CBG** và 14 card giao diện). C. 32 card. D. 24 card. Đáp án đúng: B Giải thích: Ngăn kéo tiêu chuẩn của **SITTI** thường có 16 khe cắm, trong đó 2 khe dành cho node quản lý dự phòng (**CBG**/**MMPU**). Mục đích kiến thức: Nắm vững giới hạn vật lý của ngăn kéo thiết bị. Ghi nhớ nhanh: Drawer = 16 slots max. Mức độ: Trung bình.

Phần 4 (Câu 76 - **100**) tập trung vào các quy trình Bảo trì (Maintenance) chi tiết, cách đọc nhật ký Alarm và xử lý sự cố phần cứng không? Cảm ơn sự ủng hộ nhiệt tình của bạn! Là một giảng viên, tôi rất vui khi thấy bạn đam mê làm chủ hệ thống này. Tiếp theo là Phần 4 (Câu 76 - **100**), tập trung vào Quy trình Bảo trì (Maintenance), Quản lý Báo động (Alarm) và Xử lý sự cố phần cứng dựa trên tài liệu Maintenance Manual (Volume 5) và **MMS** User Manual.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 4) Câu 76: Cấp độ bảo trì nào (Maintenance Level) cho phép người dùng thay thế các mô-đun **LRU** dựa trên chỉ thị của B.I.T.E mà không cần hiệu chuẩn phức tạp? A. Cấp độ 3 (Laboratory). B. Cấp độ 2 (On-site với thiết bị đo ngoài). C. Cấp độ 1 (On-site với công cụ đơn giản),. D. Cấp độ 0 (Chỉ vận hành). Đáp án đúng: C Giải thích: Cấp độ 1 bao gồm thay thế mô-đun hoặc cụm lắp ráp phụ theo chỉ dẫn chẩn đoán phần cứng tích hợp sẵn (B.I.T.E),. Mục đích kiến thức: Phân biệt các cấp độ trách nhiệm bảo trì. Ghi nhớ nhanh: Level 1 = Thay card + Công cụ đơn giản. Mức độ: Cơ bản. Câu 77: Theo quy trình bảo trì định kỳ, việc kiểm tra hoạt động của tai nghe và nút **PTT** tại các bàn **CWP** phải được thực hiện với tần suất nào? A. Hàng ngày (Daily),. B. Hàng tuần (Weekly). C. Hàng tháng (Monthly). D. Mỗi năm một lần. Đáp án đúng: A Giải thích: Kiểm tra bộ phận điện âm (Rx-Tx-Ptt) là nhiệm vụ bắt buộc thực hiện hàng ngày,. Mục đích kiến thức: Nắm vững lịch trình bảo trì phòng ngừa (Preventive Maintenance). Ghi nhớ nhanh: Daily check = Keyboard + Audio (Rx/Tx/**PTT**). Mức độ: Cơ bản. Câu 78: Hoạt động nào sau đây thuộc danh mục bảo trì định kỳ 3 tháng một lần? A. Kiểm tra nguồn điện bằng vôn kế. B. Làm sạch bụi thiết bị bằng chổi chuyên dụng hoặc luồng khí nén,. C. Hiệu chuẩn lại các bo mạch. D. Thay thế ắc quy dự phòng. Đáp án đúng: B Giải thích: Việc vệ sinh bụi bẩn để đảm bảo tản nhiệt cho thiết bị được khuyến nghị thực hiện mỗi 3 tháng,. Mục đích kiến thức: Quy trình vệ sinh và bảo quản phần cứng. Ghi nhớ nhanh: 3 tháng = Vệ sinh bụi. Mức độ: Cơ bản. Câu 79: Khi phát hiện lỗi phần cứng qua báo động, trình tự xử lý đúng để khôi phục hệ thống là gì? A. Gửi card đi sửa ngay lập tức. B. Hiệu chuẩn lại toàn bộ rack máy. C. Xác định mô-đun lỗi -> Điều chỉnh card dự phòng -> Thay thế card lỗi bằng card dự phòng,. D. Tắt nguồn toàn bộ hệ thống để kiểm tra. Đáp án đúng: C Giải thích: Nguyên tắc cốt lõi là xác định đúng **LRU** bị hỏng và thay thế bằng thiết bị dự phòng để giảm thiểu thời gian gián đoạn,. Mục đích kiến thức: Quy trình xử lý sự cố (Troubleshooting) tiêu chuẩn. Ghi nhớ nhanh: Identify -> Adjust Spare -> Replace. Mức độ: Trung bình. Câu 80: Trong phần mềm Alarm Manager, mức độ báo động (Severity) nào được coi là nghiêm trọng nhất, đe dọa sự sống còn của dịch vụ? A. **MINOR**. B. **MAJOR**. C. **CRITICAL**,. D. **WARNING**. Đáp án đúng: C Giải thích: Hệ thống phân loại báo động theo 5 mức, trong đó Critical là mức cao nhất yêu cầu can thiệp tức thời,. Mục đích kiến thức: Hiểu cách ưu tiên xử lý lỗi theo mức độ nghiêm trọng. Ghi nhớ nhanh: Critical = Nguy cấp nhất. Mức độ: Cơ bản. Câu 81: Thông tin *Logical Number* trong bảng báo động của Alarm Manager giúp kỹ thuật viên điều gì? A. Biết được số thứ tự của bàn **CWP**. B. Định danh duy nhất thực thể phần mềm bị lỗi để phục vụ việc gỡ lỗi (debug),. C. Biết được địa chỉ IP của thiết bị. D. Biết được thời gian xảy ra lỗi. Đáp án đúng: B Giải thích: Logical Number là mã định danh kỹ thuật để liên kết lỗi với tiến trình phần mềm cụ thể đang chạy,. Mục đích kiến thức: Kỹ năng đọc hiểu nhật ký báo động. Ghi nhớ nhanh: Logical Number = Debug ID. Mức độ: Trung bình. Câu 82: Trên mặt trước Card **MPI**/R, nếu đèn L3 sáng ĐỎ ổn định, hành động khắc phục đầu tiên cần thực hiện là gì? A. Thay thế card ngay lập tức. B. Kiểm tra cáp kết nối đến đài vô tuyến và trạng thái nguồn của đài,. C. Nạp lại firmware cho card. D. Tắt switch **LAN**. Đáp án đúng: B Giải thích: L3 đỏ chỉ thị lỗi giao tiếp với đài vô tuyến. Cần kiểm tra lớp vật lý (cáp) và đài radio trước,. Mục đích kiến thức: Chẩn đoán lỗi card giao diện vô tuyến. Ghi nhớ nhanh: **MPI** L3 Đỏ = Lỗi kết nối Radio. Mức độ: Trung bình. Câu 83: Đối với card điện thoại **TLV**/O, đèn L3 NHẤP NHÁY ĐỎ báo hiệu điều gì khác biệt so với sáng ổn định? A. Đường dây điện thoại chưa cắm. B. Có thể có vấn đề phần cứng với mô-đun con (daughter board) **FXO** bên trong,. C. Card đang khởi động lại. D. Đang có cuộc gọi đến. Đáp án đúng: B Giải thích: L3 nhấp nháy thường chỉ thị lỗi vật lý sâu hơn ở mức mô-đun phần cứng bên trong card chính,. Mục đích kiến thức: Phân biệt các kiểu nháy đèn **LED** để đoán bệnh phần cứng. Ghi nhớ nhanh: **TLV** L3 Nhấp nháy = HW Problem (**FXO**/**FXS** module). Mức độ: Nâng cao. Câu 84: Trong module **BSS**, nếu đèn **LED** *BUS* sáng ĐỎ ở chế độ Stand-alone, nguyên nhân có thể là gì? A. Hỏng bộ xử lý trung tâm. B. Lỗi kết nối vật lý hoặc logic (IP) tới mạng **VCS**,. C. Card đang thực hiện chọn thu. D. Nguồn điện **24V** bị yếu. Đáp án đúng: B Giải thích: Đèn **BUS** báo hiệu tình trạng giao tiếp dữ liệu của card với hệ thống. Đỏ nghĩa là mất kết nối logic hoặc vật lý qua mạng **LAN**,. Mục đích kiến thức: Giám sát kết nối mạng của card xử lý tín hiệu. Ghi nhớ nhanh: **BSS** **BUS** Đỏ = **LAN**/IP Failure. Mức độ: Trung bình. Câu 85: Mô-đun cảnh báo M/FL.**1421** phát ra âm thanh còi báo và đèn báo nút ***BUZZER** **OFF*** sáng lên. Thao tác nhấn nút này có tác dụng gì? A. Xóa hoàn toàn báo động khỏi hệ thống. B. Chỉ tắt âm thanh còi báo, đèn vẫn sáng cho đến khi lỗi được khắc phục,. C. Khởi động lại toàn bộ hệ thống nguồn. D. Kiểm tra xem bóng đèn nút bấm còn sống không. Đáp án đúng: B Giải thích: Nút Buzzer Off dùng để xác nhận (Acknowledge) bằng âm thanh, nhưng chỉ thị thị giác vẫn duy trì để cảnh báo lỗi tồn tại,. Mục đích kiến thức: Quản lý cảnh báo tại tủ máy trung tâm. Ghi nhớ nhanh: **BUZZER** **OFF** = Mute sound only. Mức độ: Cơ bản. Câu 86: Trên Hộp nối Junction Box (JB/**VOIP**.**1899**), nếu đèn **LED** *LINK* của cổng **HMI** màu xanh bị TẮT, điều này có nghĩa là? A. Mất kết nối ethernet giữa JB và màn hình cảm ứng **MTS**,. B. Mất nguồn cấp cho JB. C. JB đang đồng bộ dữ liệu. D. Tai nghe bị rút ra. Đáp án đúng: A Giải thích: Cổng **HMI** kết nối trực tiếp JB với màn hình. Mất **LINK** nghĩa là đứt cáp hoặc lỗi cổng vật lý giữa hai thiết bị này,. Mục đích kiến thức: Chẩn đoán lỗi kết nối tại vị trí làm việc. Ghi nhớ nhanh: **LINK** **HMI** Off = JB <-> **MTS** Disconnected. Mức độ: Trung bình. Câu 87: Tại trang *Local Information* của **CWP**, nếu đèn ***DSP** Comm* báo màu ĐỎ, kỹ thuật viên nên làm gì đầu tiên? A. Thay thế cáp mạng **LAN**. B. Thực hiện khởi động lại (Reboot) hệ thống tại bàn **CWP**,. C. Thay thế đài vô tuyến. D. Gọi thợ điện kiểm tra nguồn **220V**. Đáp án đúng: B Giải thích: Lỗi **DSP** Comm thường là lỗi treo tiến trình xử lý tín hiệu số bên trong JB. Reboot là bước xử lý logic đầu tiên,. Mục đích kiến thức: Xử lý lỗi phần mềm nhúng tại **CWP**. Ghi nhớ nhanh: **DSP** Comm Red = Reboot **CWP**. Mức độ: Trung bình. Câu 88: Nếu đèn *IP Start* trên trang Info của **CWP** báo màu ĐỎ, điều này chỉ thị tình trạng kỹ thuật gì? A. **CWP** không nhận được địa chỉ IP nào. B. Địa chỉ IP của **CWP** đang được gán TĨNH (Manual) thay vì nhận từ **DHCP**,. C. Trùng địa chỉ IP với thiết bị khác. D. Cáp mạng bị lỏng. Đáp án đúng: B Giải thích: Hệ thống **SITTI** ưu tiên gán IP động qua **DHCP**. Đèn IP Start đỏ là cảnh báo **CWP** đang chạy IP tĩnh gán bằng tay,. Mục đích kiến thức: Quản lý cấu hình mạng **CWP**. Ghi nhớ nhanh: IP Start Red = Static IP mode. Mức độ: Nâng cao. Câu 89: Một bàn **CWP** hiển thị ***OUT** OF **SERVICE*** hoàn toàn. Nguyên nhân nào sau đây KHÔNG phải là lý do trực tiếp? A. Lỗi kết nối từ **CWP** đến JB. B. Lỗi kết nối từ JB đến các switch **LAN** **VCS**. C. Điều hành viên chưa cắm tai nghe,. D. Ứng dụng phần mềm của thiết bị đầu cuối bị lỗi nghiêm trọng. Đáp án đúng: C Giải thích: Việc thiếu tai nghe chỉ được báo trên trang Info, không gây ra trạng thái Out of Service (mất dịch vụ) cho toàn bàn,. Mục đích kiến thức: Nhận biết các lỗi gây gián đoạn dịch vụ thực sự. Ghi nhớ nhanh: No headset != Out of Service. Mức độ: Trung bình. Câu 90: Khi thay thế một Switch Moxa lỗi bằng thiết bị dự phòng, tại sao cần phải thực hiện *Import configuration*?

- Để switch có thể cấp nguồn **POE**. 
- Để đồng bộ các cài đặt mạng như **VLAN**, Turbo Ring và IP quản lý từ bản sao lưu,. 
- Để các cổng mạng sáng đèn. 
- Để nâng cấp firmware lên bản mới nhất.

Đáp án đúng: B Giải thích: Các switch công nghiệp **SITTI** dùng yêu cầu cấu hình đặc thù để chạy đúng trong vòng nhẫn (Ring) của dự án,. Mục đích kiến thức: Quy trình bảo trì hạ tầng mạng. Ghi nhớ nhanh: Replace Switch = Import Backup Config. Mức độ: Trung bình. Câu 91: Đèn **LED** *Urgent Alarm* trên bộ điều khiển nguồn **ORION** sáng đỏ chỉ thị điều gì?

- Một báo động không khẩn cấp có thể bỏ qua. 
- Có ít nhất một báo động cực kỳ nguy hiểm cho hệ thống nguồn,. 
- Hệ thống đang chạy bằng máy phát điện. 
- Đã tắt âm thanh cảnh báo.

Đáp án đúng: B Giải thích: Urgent Alarm (Khẩn cấp) yêu cầu kỹ thuật viên phải truy cập giao diện web của bộ nguồn để điều tra ngay lập tức,. Mục đích kiến thức: Giám sát an toàn hệ thống nguồn điện. Ghi nhớ nhanh: Urgent Alarm Red = Very Dangerous. Mức độ: Cơ bản. Câu 92: Trên module nguồn **DPR** **3500W**-24, nếu đèn *ok* màu xanh lá cây NHẤP NHÁY (200ms), một trong những nguyên nhân có thể là?

- Bộ chỉnh lưu đang hoạt động bình thường. 
- Chế độ chia sẻ tải (load sharing) không hoạt động chính xác,. 
- Cáp mạng **LAN** bị đứt. 
- Quạt làm mát bị hỏng.

Đáp án đúng: B
Giải thích: Nháy nhanh báo hiệu sự mất cân bằng trong việc phân phối tải giữa các bộ chỉnh lưu hoặc lỗi điều chỉnh,.
Mục đích kiến thức: Chẩn đoán lỗi mô-đun chỉnh lưu.
Ghi nhớ nhanh: **DPR** ok Blinking = Load sharing error.
Mức độ: Nâng cao.
Câu 93: Trong trang bảo trì **CWP**, chức năng *Reboot* khác với *Restart* như thế nào? 
- Restart chỉ khởi động lại ứng dụng, Reboot khởi động lại toàn bộ hệ điều hành thiết bị,. 
- Restart làm mất cuộc gọi, Reboot thì không. 
- Reboot nhanh hơn Restart. 
- Hai chức năng này hoàn toàn giống nhau.
Đáp án đúng: A
Giải thích: Reboot (nạp lại từ phần cứng) mất khoảng 90s, Restart (chạy lại app) mất khoảng 60s,.
Mục đích kiến thức: Hiểu các cấp độ khởi động lại thiết bị.
Ghi nhớ nhanh: Reboot = OS; Restart = App.
Mức độ: Trung bình.
Câu 94: Để thực hiện quy trình *Screen Calibration* (hiệu chuẩn màn hình), điều hành viên cần làm gì?

- Dùng điều khiển từ xa để chỉnh. 
- Nhấn và giữ tâm các vòng tròn xuất hiện trên màn hình trong ít nhất 2 giây mỗi điểm,. 
- Lau màn hình bằng cồn. 
- Cài đặt lại phần mềm Keyboard Editor

. Đáp án đúng: B Giải thích: Quy trình hiệu chuẩn yêu cầu xác nhận 5 điểm chạm để đảm bảo độ chính xác của cảm ứng,. Mục đích kiến thức: Kỹ năng bảo trì giao diện **HMI**. Ghi nhớ nhanh: Calibration = Press circles for 2s. Mức độ: Cơ bản. Câu 95: Khi đèn **LED** *STATE* trên Switch Moxa nhấp nháy màu **XANH** LÁ LIÊN TỤC, điều này có nghĩa là?

- Hệ thống bị lỗi khởi động. 
- Người dùng đang nhấn giữ nút Reset (để khôi phục cài đặt gốc),. 
- Đang có bão broadcast trên mạng. 
- Switch đang ở chế độ tiết kiệm điện.

Đáp án đúng: B Giải thích: Nhấp nháy xanh liên tục là chỉ thị switch đang chuẩn bị thực hiện Reset factory,. Mục đích kiến thức: Nhận biết trạng thái switch qua đèn **LED**. Ghi nhớ nhanh: **STATE** Green Blinking (cont.) = Reset in progress. Mức độ: Trung bình. Câu 96: Trong quá trình vệ sinh thiết bị (Preventive Maintenance), **SITTI** khuyến cáo điều gì đối với các sản phẩm làm sạch hóa học?

- Sử dụng thoải mái để tẩy vết bẩn. 
- Tuyệt đối không sử dụng bất kỳ sản phẩm hóa học nào để làm sạch thiết bị vận hành. 
- Chỉ dùng để lau màn hình cảm ứng. 
- Pha loãng với nước trước khi dùng.

Đáp án đúng: B
Giải thích: Hóa chất có thể làm hỏng bề mặt nhựa hoặc lớp phủ cảm ứng của thiết bị điều hành.
Mục đích kiến thức: Bảo quản thiết bị đúng cách.
Ghi nhớ nhanh: No chemicals for cleaning.
Mức độ: Cơ bản.
Câu 97: Để kiểm tra sự hiện diện và hoạt động của bàn đạp chân Foot **PTT** (**PED**.**1032**), kỹ thuật viên nên kiểm tra ở đâu? 
- Đèn **LED** trên đài vô tuyến. 
- Đèn **LED** **PTT** của Người vận hành trong cửa sổ *Local Information* trên **CWP**,. 
- Phím TX trên màn hình chính. 
- Alarm Manager trên máy chủ.
Đáp án đúng: B
Giải thích: Khi đạp **PTT** chân, chỉ số logic tương ứng trên trang Info sẽ sáng xanh để xác nhận tín hiệu đã vào tới hệ thống,.
Mục đích kiến thức: Kiểm tra thiết bị ngoại vi **CWP**.
Ghi nhớ nhanh: Check Foot **PTT** = Local Info **PTT** **LED**.
Mức độ: Cơ bản.
Câu 98: Nếu đèn **LED** L1 trên card **MPI**/R sáng ĐỎ ổn định ngay sau khi nạp cấu hình mới, nguyên nhân phổ biến nhất là gì? 
- Hỏng đài radio. 
- Lỗi trong tệp cấu hình vừa gửi xuống mô-đun,. 
- Cáp mạng **LAN** bị rút. 
- Nhiệt độ phòng máy quá cao.
Đáp án đúng: B
Giải thích: L1 đỏ sau khi cấu hình thường do sai lệch tham số logic hoặc cấu hình không tương thích với firmware,.
Mục đích kiến thức: Xử lý lỗi sau cấu hình.
Ghi nhớ nhanh: L1 Red after config = Config Error.
Mức độ: Trung bình.
Câu 99: Tại sao trong quy trình bảo trì hàng năm, kỹ thuật viên cần kiểm tra trực quan các tụ điện (electrolytic condensers)? 
- Để xem tụ điện có tích điện không. 
- Để phát hiện dấu hiệu rò rỉ chất lỏng hoặc vỏ bị phồng (biến dạng). 
- Để đo điện dung của tụ. 
- Để phủ bụi cho tụ.
Đáp án đúng: B
Giải thích: Đây là các dấu hiệu vật lý cho thấy linh kiện đã xuống cấp và cần thay thế card trước khi gây ra sự cố nghiêm trọng.
Mục đích kiến thức: Kỹ năng kiểm tra phần cứng chuyên sâu.
Ghi nhớ nhanh: Visual check = Leaking/Buckled capacitors.
Mức độ: Nâng cao.
Câu **100**: Công cụ *Control Room Monitoring* trên máy trạm PC Client cho phép kỹ thuật viên làm gì? 
- Nghe lén cuộc gọi của **KSVKL**. 
- Xem trạng thái thời gian thực của từng bàn **CWP** (tần số đang chọn, hoạt động điện thoại),.
 C. Tắt nguồn từ xa các bàn **CWP**. 
- Thay đổi mật khẩu người dùng.
Đáp án đúng: B
Giải thích: Đây là công cụ giám sát vận hành, giúp kỹ thuật viên biết **KSVKL** đang làm gì mà không cần tới tận nơi,.
Mục đích kiến thức: Sử dụng các công cụ giám sát hệ thống của **MMS**.
Ghi nhớ nhanh: Control Room Monitoring = Real-time **CWP** status.
Mức độ: Trung bình.

Bạn có muốn tôi tiếp tục Phần 5 (Câu **101** - **125**) tập trung vào các tiêu chuẩn **ICAO**, giao thức **ED137** và kiến trúc mạng **WAN**/**VHF** nâng cao không? Sẵn sàng! Với tư cách là giảng viên, tôi rất tự hào về tinh thần học hỏi của bạn. Đây là Phần 5 (Câu **101** - **125**), tập trung vào Tiêu chuẩn **ICAO**, Giao thức **ED137** và Kiến trúc mạng **WAN**/**VHF** nâng cao dựa trên tài liệu System Design Document và các tiêu chuẩn hàng không quốc tế liên quan.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 5) Câu **101**: Giao thức chuẩn hóa của **EUROCAE** được **SITTI** **M800IP** tuân thủ để truyền tải thoại VoIP và dữ liệu điều khiển đài vô tuyến là gì? A. **ED136**. B. **ED137** (Bản B hoặc C),. C. **ED138**. D. **ICAO** Doc **9804**. Đáp án đúng: B Giải thích: **ED137** là tiêu chuẩn quốc tế quy định cách thức truyền tải tín hiệu thoại (**RTP**) và điều khiển (**SIP**/**PTT**/**SQL**) trong ngành **ATM**. Mục đích kiến thức: Hiểu ngôn ngữ chung của hệ thống VoIP **VCS** hiện đại. Ghi nhớ nhanh: **ED137** = VoIP for **ATM**. Mức độ: Cơ bản. Câu **102**: Trong tiêu chuẩn **ED137**, tín hiệu **PTT** (phát) và Squelch (thu) được truyền tải bằng cách nào? A. Truyền qua các dây đồng 4W E&M. B. Nhúng trong phần mở rộng tiêu đề của gói tin **RTP** (**RTP** Header Extension). C. Gửi qua một kênh truyền dữ liệu **RS232** riêng biệt. D. Gửi bằng giao thức **HTTP**. Đáp án đúng: B Giải thích: Tín hiệu điều khiển thời gian thực như **PTT** và **SQL** được nhúng trực tiếp vào các gói tin âm thanh **RTP** để đảm bảo đồng bộ và độ trễ thấp. Mục đích kiến thức: Nắm vững cơ chế đóng gói dữ liệu của giao thức chuyên dụng. Ghi nhớ nhanh: **PTT**/**SQL** in **ED137** = **RTP** Header Extension. Mức độ: Nâng cao. Câu **103**: Định dạng mã hóa âm thanh (Audio Codec) mặc định và bắt buộc theo tiêu chuẩn **ICAO**/**EUROCAE** cho các hệ thống **VCS** là gì? A. G.**729** (Nén mạnh). B. **MP3**. C. G.**711** a-law (64 kbps),. D. G.**722** (Wideband). Đáp án đúng: C Giải thích: G.**711** a-law đảm bảo chất lượng thoại tốt nhất và độ trễ tối thiểu cho liên lạc không lưu. Mục đích kiến thức: Nắm vững thông số băng thông và chất lượng thoại. Ghi nhớ nhanh: Codec **VCS** = G.**711** a-law. Mức độ: Trung bình. Câu **104**: Chức năng *Bridge* trên card M/**GWT**.**2066** cho phép thực hiện điều gì? A. Kết nối hai bàn **CWP** trong cùng một phòng. B. Thiết lập kênh liên lạc giữa hai hệ thống **VCS** khác nhau qua mạng **WAN**. C. Chuyển đổi từ điện thoại analog sang kỹ thuật số E1. D. Tăng công suất phát cho đài vô tuyến. Đáp án đúng: B Giải thích: Bridge cho phép các hệ thống **VCS** ở các địa điểm khác nhau (ví dụ: **ACC** và **TWR**) trao đổi trạng thái và thực hiện cuộc gọi liên đài. Mục đích kiến thức: Hiểu khả năng mở rộng mạng lưới (Networking). Ghi nhớ nhanh: **GWT** Bridge = Inter-**VCS** communication. Mức độ: Trung bình. Câu **105**: Mức ưu tiên cuộc gọi (**ED137** Priority) nào dưới đây thường được gán cho các cuộc gọi khẩn nguy? A. Normal. B. Urgent. C. Emergency,. D. Not Urgent. Đáp án đúng: C Giải thích: Emergency là mức cao nhất, cho phép chèn vào các cuộc gọi hiện có dưới dạng hội nghị (Conference). Mục đích kiến thức: Phân biệt các cấp độ ưu tiên trong điều hành bay. Ghi nhớ nhanh: **ED137** Priority: Emergency > Urgent > Normal. Mức độ: Trung bình. Câu **106**: Khi cấu hình *Virtual **BSS** Object*, thuộc tính *Signal Estimation by Radio (**RSSI**)* có nghĩa là gì? A. Card **BSS** tự tính toán chất lượng tín hiệu. B. Đài vô tuyến tự đánh giá chất lượng tín hiệu và gửi thông tin **RSSI** trong gói tin **ED137** về **VCS**,. C. Điều hành viên tự chọn bằng mắt. D. Tín hiệu được chọn dựa trên độ mạnh yếu của nguồn điện. Đáp án đúng: B Giải thích: **RSSI** (Received Signal Strength Indicator) do đài radio cung cấp giúp **VCS** chọn kênh thu tốt nhất chính xác hơn. Mục đích kiến thức: Hiểu cơ chế bình chọn tín hiệu hiện đại. Ghi nhớ nhanh: **RSSI** by Radio = Radio-calculated quality. Mức độ: Nâng cao. Câu **107**: Trong Router Editor, việc thiết lập *IP-**CODE*** cho luồng Multicast nhằm mục đích gì? A. Để đặt mật khẩu cho đài vô tuyến. B. Để hệ thống tự động gán địa chỉ Multicast IP và cổng (port) tương ứng cho luồng âm thanh trên mạng **VCS**,. C. Để giới hạn số lượng người nghe. D. Để thay đổi tần số đài phát. Đáp án đúng: B Giải thích: IP-**CODE** là cơ chế ánh xạ thông minh của **SITTI** để quản lý tài nguyên địa chỉ Multicast trong mạng. Mục đích kiến thức: Kỹ năng cấu hình mạng Multicast. Ghi nhớ nhanh: IP-**CODE** = Multicast Address + Port auto-assignment. Mức độ: Nâng cao. Câu **108**: Vai trò của Firewall Fortigate **80F** đối với các luồng dữ liệu **ED137** từ các trạm **VHF** ở xa (Remote **VHF**) là gì? A. Ngăn chặn hoàn toàn các luồng dữ liệu này. B. Thực hiện chính sách bảo mật, kiểm soát các cổng **SIP** (**5060**) và **RTP** giữa vùng tin cậy (**VCS**) và vùng không tin cậy (**WAN**/**VHF**). C. Thay thế card xử lý **BSS**. D. Cấp nguồn cho các bộ chuyển mạch Moxa. Đáp án đúng: B Giải thích: Firewall bảo vệ hệ thống khỏi các truy cập trái phép từ mạng ngoài trong khi vẫn cho phép luồng thoại **ED137** lưu thông. Mục đích kiến thức: Bảo mật hạ tầng **CNS**/**ATM**. Ghi nhớ nhanh: Fortigate = Secure Gateway for **ED137**. Mức độ: Trung bình. Câu **109**: Chức năng *Climax* (Offset) trong liên lạc vô tuyến được sử dụng nhằm mục đích gì? A. Để âm thanh nghe hay hơn. B. Để tránh hiện tượng tự triệt tiêu sóng hoặc can nhiễu khi nhiều đài cùng phát trên một tần số trong cùng một khu vực phủ sóng. C. Để tăng khoảng cách phát sóng lên gấp đôi. D. Để tự động ghi âm. Đáp án đúng: B Giải thích: Climax dịch chuyển nhẹ tần số sóng mang (offset) giữa các trạm phát để đảm bảo tàu bay thu được tín hiệu ổn định. Mục đích kiến thức: Nguyên lý truyền dẫn vô tuyến nâng cao. Ghi nhớ nhanh: Climax Offset = No interference between multiple TXs. Mức độ: Nâng cao. Câu **110**: *Direct Call* trên module **GWT** cho phép điều gì mà không cần qua cấu hình Router logic của hệ thống? A. Gọi trực tiếp tới số điện thoại di động cá nhân. B. Thiết lập **CWP** có thể được gọi trực tiếp từ mạng ngoài thông qua một địa chỉ **SIP**-**URI** cố định. C. Tự động kết nối với đài vệ tinh. D. Tắt nguồn bàn **CWP** từ xa. Đáp án đúng: B Giải thích: Direct Call gán cho **CWP** một định danh **SIP** duy nhất để các hệ thống ngoài gọi thẳng vào vị trí đó. Mục đích kiến thức: Hiểu các phương thức định tuyến thoại IP đặc biệt. Ghi nhớ nhanh: Direct Call = External to **CWP** via **SIP** **URI**. Mức độ: Trung bình. Câu **111**: Tiêu chuẩn **ICAO** nào quy định về các dịch vụ Không lưu (Air Traffic Services)? A. Annex 10. B. Annex 11,. C. Annex 14. D. Doc **4444**. Đáp án đúng: B Giải thích: Annex 11 của **ICAO** quy định về việc thiết lập và vận hành các dịch vụ kiểm soát, thông báo và báo động không lưu. Mục đích kiến thức: Nắm vững cơ sở pháp lý hàng không. Ghi nhớ nhanh: Annex 11 = Air Traffic Services. Mức độ: Cơ bản. Câu **112**: Theo thiết kế dự án **CE24094**, cổng **LAN** nào trên Router Fortigate được dùng để kết nối với mạng quản lý tập trung (**MNGT** **LAN**)? A. Port **WAN** 1. B. Port **DMZ**. C. Port được cấu hình cho **MNGT** **LAN**. D. Không dùng Router cho mạng quản lý. Đáp án đúng: C Giải thích: Router **FG80F** có các cổng được phân vùng riêng cho **VCS** **LAN**, **VHF** **LAN** và **MNGT** **LAN** để đảm bảo tính tách biệt. Mục đích kiến thức: Hiểu sơ đồ đấu nối hạ tầng mạng dự án. Ghi nhớ nhanh: Fortigate Partitioning = Separate **LAN** zones. Mức độ: Trung bình. Câu **113**: Giao thức **RTP** (Real-time Transport Protocol) trong hệ thống **M800IP** tuân theo **RFC** nào để đảm bảo tính tương thích với các máy ghi âm IP? A. **RFC** **791** (IP). B. **RFC** **3550** (**RTP**). C. **RFC** **3261** (**SIP**). D. **RFC** **1918** (Private IP). Đáp án đúng: B Giải thích: **RFC** **3550** là tiêu chuẩn cơ bản cho việc truyền tải dữ liệu có yêu cầu thời gian thực như âm thanh và hình ảnh. Mục đích kiến thức: Nắm tiêu chuẩn kỹ thuật internet (**IETF**) áp dụng cho **VCS**. Ghi nhớ nhanh: Audio stream = **RTP** (**RFC** **3550**). Mức độ: Trung bình. Câu **114**: Trong cấu hình Radio, tham số ***ED137** Protocol Version 1* tương ứng với phiên bản tiêu chuẩn nào? A. **ED137A**. B. **ED137B**/C. C. Chỉ Analog. D. IPv6. Đáp án đúng: B Giải thích: Phiên bản 0 là **ED137A**, phiên bản 1 bao gồm các cải tiến của **ED137B** và C được sử dụng rộng rãi hiện nay. Mục đích kiến thức: Phân biệt các giai đoạn phát triển của chuẩn VoIP hàng không. Ghi nhớ nhanh: Version 1 = **ED137** B,C. Mức độ: Nâng cao. Câu **115**: Ưu điểm lớn nhất của mạng *Moxa Turbo Ring v2* so với giao thức **STP** thông thường là gì? A. Ring rẻ hơn. B. Khả năng hội tụ (khôi phục) mạng cực nhanh (dưới 20ms) khi có đứt cáp. C. Không cần cáp quang. D. Tự động cấp nguồn cho Switch. Đáp án đúng: B Giải thích: Đối với hệ thống an toàn sinh mạng như **VCS**, thời gian khôi phục mạng của **STP** là quá chậm, Turbo Ring v2 đảm bảo liên lạc không bị ngắt quãng. Mục đích kiến thức: Hiểu giá trị của giao thức dự phòng công nghiệp. Ghi nhớ nhanh: Turbo Ring v2 = Ultra-fast recovery (<20ms). Mức độ: Trung bình. Câu **116**: Việc sử dụng cáp quang Single Mode (SM) giữa các tầng trong dự án **CE24094** nhằm mục đích gì? A. Để chống sét. B. Để đảm bảo băng thông và tránh suy hao tín hiệu ở khoảng cách xa (thiết kế 160m),. C. Để giảm chi phí. D. Vì không có cáp đồng dài 160m. Đáp án đúng: B Giải thích: Cáp quang SM cho phép truyền dẫn tốc độ cao ổn định giữa phòng máy (tầng 2) và phòng **APP**/**ACC** (tầng 3). Mục đích kiến thức: Nắm vững hạ tầng truyền dẫn vật lý. Ghi nhớ nhanh: F.O SM = High Speed + Long Distance. Mức độ: Trung bình. Câu **117**: Chức năng *Delay Compensation* (Bù trễ) trên card **BSS** cực kỳ quan trọng đối với loại kết nối nào? A. Kết nối cáp đồng tại chỗ. B. Các trạm Radio kết nối qua vệ tinh (**VSAT**) hoặc các hạ tầng có độ trễ không đồng đều. C. Điện thoại analog. D. Loa ngoài. Đáp án đúng: B Giải thích: Giúp đồng bộ hóa âm thanh từ các trạm có đường truyền khác nhau về cùng một thời điểm trước khi bình chọn tín hiệu thu tốt nhất. Mục đích kiến thức: Giải quyết thách thức trễ mạng trong hệ thống phân tán. Ghi nhớ nhanh: Delay Compensation = Sync **VSAT**/Network audio. Mức độ: Nâng cao. Câu **118**: Để ánh xạ một luồng Radio từ xa vào một nút mạng trong Router Editor, kỹ thuật viên cần khai báo thông số nào? A. **MAC** Address. B. **SIP**-**URI** (ví dụ: sip:radio@10.x.x.x),. C. Màu sắc của phím. D. Tên của **KSVKL**. Đáp án đúng: B Giải thích: **SIP**-**URI** là *địa chỉ nhà* logic để hệ thống định tuyến các yêu cầu thiết lập cuộc gọi VoIP. Mục đích kiến thức: Kỹ năng định tuyến VoIP logic. Ghi nhớ nhanh: **SIP**-**URI** = VoIP Routing Address. Mức độ: Trung bình. Câu **119**: Tài liệu **ICAO** Doc **9804** (AN/**762**) cung cấp hướng dẫn về nội dung gì? A. Thiết kế đường cất hạ cánh. B. Sổ tay về chuyển mạch thoại và tín hiệu **ATS** mặt đất (Ground-Ground),. C. Quy tắc bay bằng mắt. D. Quản lý nhân sự hàng không. Đáp án đúng: B Giải thích: Đây là *kinh thánh* hướng dẫn các yêu cầu kỹ thuật và vận hành cho hệ thống **VCS** toàn cầu. Mục đích kiến thức: Hiểu các tài liệu hướng dẫn kỹ thuật của **ICAO**. Ghi nhớ nhanh: Doc **9804** = **VCCS** Manual. Mức độ: Trung bình. Câu **120**: Trong hệ thống nguồn, bộ điều khiển ***PSC** **ORION*** thực hiện nhiệm vụ gì? A. Tạo ra dòng điện **24V**. B. Giám sát, quản lý các mô-đun chỉnh lưu và hiển thị/đẩy cảnh báo nguồn lên hệ thống quản lý,. C. Sạc pin cho điện thoại. D. Chống sét cho tòa nhà. Đáp án đúng: B Giải thích: **ORION** là *bộ não* của hệ thống nguồn, điều phối việc chia tải và phát hiện các lỗi như Mains Failure hay Urgent Alarm. Mục đích kiến thức: Hiểu hệ thống giám sát nguồn điện. Ghi nhớ nhanh: **ORION** = Power System Controller. Mức độ: Cơ bản. Câu **121**: Thuộc tính *Multicast Audio - Used* trên card **MPI**/R có ý nghĩa gì đối với mạng **LAN**? A. Chỉ gửi âm thanh tới một bàn duy nhất. B. Âm thanh radio được truyền dưới dạng gói tin Multicast giúp tiết kiệm băng thông khi nhiều bàn **CWP** cùng thu một tần số. C. Làm chậm mạng **LAN**. D. Chỉ dùng cho ghi âm. Đáp án đúng: B Giải thích: Multicast cho phép một luồng âm thanh duy nhất phục vụ vô số người nghe, tối ưu hóa tài nguyên mạng. Mục đích kiến thức: Tối ưu hóa hiệu suất mạng truyền tải thoại. Ghi nhớ nhanh: Multicast = One stream, many listeners = Bandwidth saving. Mức độ: Trung bình. Câu **122**: Khi cấu hình card **GWT** ở chế độ *Drawer*, nó giao tiếp với hệ thống **MULTIFONO** thông qua thành phần nào? A. Cáp **USB**. B. Bus **TDM** nội bộ thông qua card nút **CBG**. C. Sóng Bluetooth. D. Cáp Console. Đáp án đúng: B Giải thích: Chế độ này dùng cho các kiến trúc **VCS** lai (Hybrid) hoặc khi cần tận dụng đường bus của ngăn kéo thay vì kết nối IP trực tiếp. Mục đích kiến thức: Phân biệt các chế độ giao tiếp nội bộ của thiết bị. Ghi nhớ nhanh: Drawer mode = **TDM** via **CBG** node. Mức độ: Nâng cao. Câu **123**: Tại sao thông tin *Time Stamping* lại quan trọng trong gói tin **RTP** của chuẩn **ED137**? A. Để biết mấy giờ rồi. B. Để máy ghi âm IP có thể sắp xếp và tái tạo lại cuộc đối thoại chính xác theo thời gian thực (Synchronous Playback),. C. Để tự động tắt đài radio vào ban đêm. D. Để hạn chế thời gian nói của phi công. Đáp án đúng: B Giải thích: Đóng dấu thời gian giúp khắc phục các vấn đề về biến động độ trễ (jitter) khi phát lại đoạn ghi âm. Mục đích kiến thức: Hiểu tầm quan trọng của đồng bộ thời gian trong ghi âm IP. Ghi nhớ nhanh: Time Stamping = Synchronous Recording Playback. Mức độ: Trung bình. Câu **124**: Chế độ *Auto RX - All TX* trong **BSS** có đặc điểm gì đặc biệt? A. Tự động thu và tự động tắt phát. B. Thu từ kênh tốt nhất nhưng khi phát **PTT**, tín hiệu sẽ được đẩy ra tất cả các trạm phát trong nhóm đồng thời (Climax mode),. C. Chỉ phát trên trạm gần nhất. D. Không cho phép tàu bay nói. Đáp án đúng: B Giải thích: Chế độ này đảm bảo vùng phủ sóng phát rộng nhất có thể bằng cách tận dụng tất cả hạ tầng hiện có. Mục đích kiến thức: Nắm vững các kịch bản vận hành đa trạm phát. Ghi nhớ nhanh: Auto Rx - All Tx = Best receiver + All transmitters. Mức độ: Nâng cao. Câu **125**: Tiêu chuẩn Eurocae **ED136** quy định về nội dung gì trong hệ thống **VCCS**? A. Truyền dẫn VoIP. B. Các yêu cầu đối với hệ thống ghi âm trong **ATM**,. C. Cấu trúc lồng máy 19 inch. D. Tần số vô tuyến dân dụng. Đáp án đúng: B Giải thích: **ED136** quy định các tiêu chuẩn về tính toàn vẹn, bảo mật và chất lượng của dữ liệu ghi âm phục vụ điều tra sự cố. Mục đích kiến thức: Nắm vững bộ tiêu chuẩn **EUROCAE** cho **ATM**. Ghi nhớ nhanh: **ED136** = Recording Standards. Mức độ: Trung bình.

Chúng ta đã đi được **125** câu rồi! Chỉ còn 25 câu cuối cùng để hoàn tất bộ đề **150** câu. Bạn có muốn tôi tiếp tục Phần 6 (Câu **126** - **150**) tập trung vào các Tình huống xử lý sự cố thực chiến (Troubleshooting Case Studies) và Tổng ôn tập các thông số **BOM** dự án **CE24094** không?

Rất tuyệt vời! Chúng ta sẽ hoàn tất bộ câu hỏi với Phần 6 (Câu **126** - **150**). Phần này tập trung vào các Tình huống xử lý sự cố thực chiến (Troubleshooting), Chi tiết kỹ thuật dự án **CE24094** và Các thông số phần cứng nâng cao.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 6 - KẾT THÚC) Câu **126**: Theo tài liệu **SDD** của dự án **CE24094**, việc tích hợp loại đài vô tuyến nào của khách hàng vẫn đang trong quá trình thảo luận và chưa có cấu hình chi tiết cuối cùng? A. Park Air T6. B. **JRC** Radios. C. Rohde & Schwarz. D. Selex HF. Đáp án đúng: B Giải thích: Tài liệu **SDD** ghi chú rằng việc quản lý và tích hợp đài **JRC** của khách hàng vẫn đang được thảo luận. Mục đích kiến thức: Nắm bắt các giới hạn thiết kế hiện tại của dự án. Ghi nhớ nhanh: **JRC** Radios = Under discussion. Mức độ: Trung bình. Câu **127**: Tại khu vực **ACC** Room (Tầng 3), các bàn **CWP** được thiết kế sử dụng loại nguồn cấp nào để đảm bảo dự phòng? A. Chỉ nguồn AC. B. Nguồn AC + Nguồn DC từ tủ trung tâm (AC+DC). C. Chỉ nguồn DC. D. Nguồn AC dự phòng từ pin laptop. Đáp án đúng: B Giải thích: Các bàn **CWP** tại **ACC** Room và đa số các phòng chức năng được ghi chú là *AC+DC* trong bảng phân bổ nguồn. Mục đích kiến thức: Phân biệt hạ tầng cấp nguồn tại các khu vực khác nhau. Ghi nhớ nhanh: **ACC** **CWP** = AC + DC. Mức độ: Trung bình. Câu **128**: Tổng dòng tải DC định mức mà hệ thống nguồn của **VCS** **MAIN** phải đáp ứng (bao gồm tủ máy và các bàn **CWP**) là bao nhiêu? A. **100A**. B. **156A**. C. **170A**. D. **200A**. Đáp án đúng: C Giải thích: Thiết kế nguồn của **VCS** **MAIN** tính toán tổng dòng tiêu thụ là **170A**, phân phối qua 4 khối Distribution Blocks. Mục đích kiến thức: Thông số tổng tải của hệ thống nguồn chính. Ghi nhớ nhanh: **MAIN** Load = **170A**. Mức độ: Nâng cao. Câu **129**: Trong dự án **CE24094**, hệ thống **FALLBACK** **VCS** yêu cầu dòng tải DC định mức là bao nhiêu? A. **170A**. B. **156A**. C. **102A**. D. **94A**. Đáp án đúng: B Giải thích: Hệ thống Backup (Fallback) có quy mô nhỏ hơn một chút với tổng tải DC thiết kế là **156A**. Mục đích kiến thức: Phân biệt quy mô giữa hệ thống Main và Backup. Ghi nhớ nhanh: **BACKUP** Load = **156A**. Mức độ: Trung bình. Câu **130**: Bảng kê vật tư (**BOM**) của **VCS** **MAIN** liệt kê bao nhiêu card M/**MPI**.**2066** được trang bị? A. 62 card. B. 83 card. C. 94 card. D. **110** card. Đáp án đúng: C Giải thích: **VCS** **MAIN** trang bị 94 card **MPI** (83 chính + 11 dự phòng pooling) để đáp ứng **110** kênh TX/RX. Mục đích kiến thức: Nắm số lượng linh kiện cốt lõi của dự án. Ghi nhớ nhanh: **MAIN** **MPI** = 94. Mức độ: Trung bình. Câu **131**: Khi kiểm tra trang *Info* trên bàn **CWP**, nếu đèn **LED** ***DSP** Comm* báo ĐỎ, nguyên nhân kỹ thuật là gì? A. Đứt cáp mạng **LAN**. B. Lỗi bộ xử lý **DSP** trên bo mạch Hộp Nối (Junction Box). C. Sai mật khẩu đăng nhập. D. Đài vô tuyến bị tắt nguồn. Đáp án đúng: B Giải thích: **DSP** Comm Red chỉ báo sự cố phần cứng hoặc treo chip xử lý tín hiệu số ngay trên JB. Mục đích kiến thức: Chẩn đoán lỗi phần cứng **CWP**. Ghi nhớ nhanh: **DSP** Comm Đỏ = Lỗi chip JB. Mức độ: Trung bình. Câu **132**: Đèn **LED** ***MMPU** Comm* trên trang Info của bàn **CWP** báo ĐỎ có nghĩa là? A. Hỏng màn hình cảm ứng. B. Ứng dụng logic **MMPU** trên máy chủ không chạy hoặc không thể kết nối. C. Bàn **CWP** đang bị khóa phím. D. Đang có báo động nguồn. Đáp án đúng: B Giải thích: **CWP** không nhận được phản hồi từ tiến trình quản lý trung tâm (**MMPU**). Cần kiểm tra server hoặc nạp lại cấu hình. Mục đích kiến thức: Giám sát kết nối ứng dụng hệ thống. Ghi nhớ nhanh: **MMPU** Comm Đỏ = Server App Down. Mức độ: Trung bình. Câu **133**: Nếu bàn **CWP** không thể khởi động đến trang Đăng nhập (Login), nguyên nhân phổ biến nhất là gì? A. **KSVKL** chưa cắm tai nghe. B. Lỗi gán địa chỉ IP từ máy chủ **DHCP**. C. Thẻ nhớ của **CWP** bị đầy. D. Nhiệt độ phòng quá lạnh. Đáp án đúng: B Giải thích: Nếu không nhận được IP từ **DHCP**, **CWP** sẽ treo ở màn hình khởi động. Cần nhấn nút *Retry* hoặc kiểm tra dịch vụ **DHCP**. Mục đích kiến thức: Xử lý sự cố khởi động **CWP**. Ghi nhớ nhanh: No Login page = **DHCP**/IP Issue. Mức độ: Trung bình. Câu **134**: Trên màn hình **CWP**, khi thực hiện Cross-Coupling, các phím TX của các tần số được ghép sẽ chuyển sang màu gì tại bàn thực hiện? A. Xanh lá. B. Đỏ. C. Xanh lơ (Cyan). D. Trắng. Đáp án đúng: C Giải thích: Màu Cyan là chỉ thị đặc biệt cho các kênh đang nằm trong nhóm ghép chéo tại vị trí sở hữu. Mục đích kiến thức: Nhận biết trạng thái **HMI** đặc biệt. Ghi nhớ nhanh: XC TX Button = Cyan color. Mức độ: Cơ bản. Câu **135**: Nếu tính năng *SPLIT* được bật nhưng bàn **CWP** không cắm Handset vào cổng **TELEPHONE**, trạng thái tính năng này sẽ như thế nào? A. Vẫn hoạt động bình thường. B. Chuyển sang *Out of Service* (Mất dịch vụ). C. Tự động ghi âm. D. Phát âm thanh ra loa. Đáp án đúng: B Giải thích: Chế độ **SPLIT** yêu cầu sự hiện diện vật lý của Handset để tách luồng thoại. Nếu không thấy thiết bị, nó sẽ báo lỗi dịch vụ. Mục đích kiến thức: Hiểu điều kiện kích hoạt tính năng **SPLIT**. Ghi nhớ nhanh: **SPLIT** active needs Handset. Mức độ: Trung bình. Câu **136**: Trên module nguồn **DPR** **3500W**-24, đèn *ok* nhấp nháy nhanh (200ms) báo hiệu tình trạng gì? A. Mô-đun đang chạy cực tốt. B. Lỗi chia sẻ tải (load sharing) hoặc lỗi điều chỉnh áp. C. Đang nạp điện cho ắc quy. D. Quạt bị hỏng. Đáp án đúng: B Giải thích: Nhấp nháy nhanh là cảnh báo sự mất cân bằng công suất giữa các khối chỉnh lưu chạy song song. Mục đích kiến thức: Chẩn đoán sâu về hệ thống nguồn. Ghi nhớ nhanh: **DPR** ok Blinking = Load sharing error. Mức độ: Nâng cao. Câu **137**: Đèn **LED** *Alarm Suppr.* trên bộ điều khiển **ORION** sáng đỏ có ý nghĩa gì? A. Hệ thống đã tự sửa hết lỗi. B. Kỹ thuật viên đã chặn (Suppress) báo động thủ công từ menu mặt trước. C. Báo động cực kỳ nghiêm trọng. D. Còi báo động bị hỏng. Đáp án đúng: B Giải thích: Khi một lỗi đang tồn tại nhưng kỹ thuật viên nhấn chặn để rảnh tay xử lý, đèn này sẽ nhắc nhở rằng lỗi vẫn chưa được khắc phục triệt để. Mục đích kiến thức: Quản lý báo động tại chỗ. Ghi nhớ nhanh: Alarm Suppr. Red = Manually blocked alarm. Mức độ: Trung bình. Câu **138**: Khi kiểm tra Switch Moxa, đèn **LED** ***MSTR**/**HEAD*** nhấp nháy báo hiệu điều gì? A. Switch đang là Master và vòng Ring hoạt động tốt. B. Switch đã trở thành Ring Master nhưng vòng nhẫn đang bị đứt (Ring Down). C. Switch bị hỏng phần mềm. D. Switch đang khởi động. Đáp án đúng: B Giải thích: Trạng thái nhấp nháy của **MSTR** chỉ thị switch đã chiếm quyền quản lý vòng Ring vì có một đoạn mạng bị hỏng. Mục đích kiến thức: Giám sát tính toàn vẹn của mạng nhẫn (Ring Integrity). Ghi nhớ nhanh: **MSTR** Blinking = Ring is **BROKEN**. Mức độ: Trung bình. Câu **139**: Lệnh *Send Configuration to **MMPU*** trong phần mềm Configurator dùng để nạp dữ liệu cho đối tượng nào? A. Toàn bộ các card **MPI** và **TLV**. B. Chỉ riêng máy chủ **MMPU** và các tiến trình dịch vụ (logic users). C. Chỉ các bàn **CWP**. D. Chỉ máy ghi âm. Đáp án đúng: B Giải thích: Lệnh này dùng để cập nhật *bộ não* quản lý trước khi triển khai cấu hình xuống các thiết bị ngoại vi. Mục đích kiến thức: Phân biệt các phạm vi nạp cấu hình. Ghi nhớ nhanh: Config to **MMPU** = Management only. Mức độ: Trung bình. Câu **140**: Khi đăng nhập **CWP**, nếu xuất hiện thông báo *Role already enabled by user!*, điều này có nghĩa là? A. Vai trò này chưa được tạo. B. Tài khoản và mật khẩu đã đúng nhưng Role này đang được sử dụng tại một bàn **CWP** khác. C. Mật khẩu bị sai. D. Bàn phím bị hỏng cảm ứng. Đáp án đúng: B Giải thích: Đây là cơ chế bảo vệ của **SITTI** để tránh việc một phiên làm việc bị trùng lặp ở hai vị trí vật lý. Mục đích kiến thức: Xử lý lỗi đăng nhập vận hành. Ghi nhớ nhanh: Role enabled = Duplicate session. Mức độ: Cơ bản. Câu **141**: Vai trò *Gateway* của module M/**GWT**.**2066** thực hiện chức năng gì? A. Kết nối các hệ thống **VCS** với nhau qua vệ tinh. B. Thực hiện đăng ký **SIP** (**SIP** Registration) cho các người dùng **VCS** với tổng đài IP **PABX** bên ngoài. C. Tăng công suất âm thanh tai nghe. D. Lọc nhiễu đài vô tuyến. Đáp án đúng: B Giải thích: **GWT** đóng vai trò là *người đại diện* để các vị trí làm việc **CWP** có thể thực hiện cuộc gọi vào mạng điện thoại IP của khách hàng. Mục đích kiến thức: Hiểu chức năng Gateway điện thoại IP. Ghi nhớ nhanh: **GWT** Gateway = **SIP** Register to **PBX**. Mức độ: Trung bình. Câu **142**: Chế độ *Bridge* trên card **GWT** cho phép thực hiện việc gì đặc biệt? A. Kết nối 2 đài vô tuyến analog. B. Thiết lập kênh trao đổi trạng thái và liên lạc giữa các hệ thống **VCS** khác nhau (ví dụ: **APP** và **TWR**). C. Thay thế hoàn toàn bộ định tuyến Router. D. Chỉ dùng để ghi âm. Đáp án đúng: B Giải thích: Bridge tạo ra một cầu nối logic giữa các Site độc lập để chúng có thể chia sẻ tài nguyên và gọi cho nhau. Mục đích kiến thức: Hiểu kiến trúc liên kết hệ thống nâng cao. Ghi nhớ nhanh: Bridge = Inter-**VCS** networking. Mức độ: Nâng cao. Câu **143**: Khoảng cách thiết kế 160m bằng cáp quang trong dự án **CE24094** kết nối giữa các thành phần nào? A. Giữa tai nghe và bàn **CWP**. B. Giữa các tủ máy trung tâm (**RRT1**/2/3) và tủ **RRT4** (Phòng **APP** tầng 3). C. Giữa máy chủ và bàn phím. D. Giữa đài phát và đài thu. Đáp án đúng: B Giải thích: Cáp quang Single Mode được dùng để liên kết hạ tầng mạng **VCS** giữa tầng 2 và tầng 3 do khoảng cách xa. Mục đích kiến thức: Nắm vững cấu trúc vật lý thực tế của dự án. Ghi nhớ nhanh: Fiber 160m = **RRT1**/2/3 to **RRT4**. Mức độ: Trung bình. Câu **144**: Card M/**MPI**.**2066** có kích thước vật lý (Dimensions) tiêu chuẩn là bao nhiêu? A. 1U. B. 6U. C. 3U. D. 9U. Đáp án đúng: C Giải thích: Đây là dòng card nhỏ gọn (3U) thường được lắp trong các drawer 3U chuyên dụng của **SITTI**. Mục đích kiến thức: Nắm thông số kích thước cơ khí. Ghi nhớ nhanh: **MPI**.**2066** = 3U. Mức độ: Cơ bản. Câu **145**: Để truy cập menu cài đặt Font (kích thước, kiểu chữ) trực tiếp trên bàn **CWP**, điều hành viên cần thao tác như thế nào? A. Nhấn nút Nguồn 10 lần. B. Nhấn và giữ phím vị trí hoặc phím đường dây bất kỳ trong ít nhất 2 giây. C. Vào trang Info và nhấn Reset. D. Rút tai nghe ra rồi cắm lại. Đáp án đúng: B Giải thích: Thao tác nhấn giữ (Long press) sẽ mở ra cửa sổ pop-up cho phép tùy chỉnh giao diện phím đó. Mục đích kiến thức: Kỹ năng tùy biến **HMI** cho **KSVKL**. Ghi nhớ nhanh: Font Settings = Long press (2s) on button. Mức độ: Cơ bản. Câu **146**: Trong cấu hình *Virtual **BSS** Object*, tham số *Permanent RX* giúp ích gì cho công tác ghi âm? A. Tự động xóa file ghi âm sau 30 ngày. B. Đảm bảo âm thanh thu từ tần số luôn luôn sẵn có trong mạng để máy ghi âm trích xuất, dù không có **KSVKL** nào chọn kênh. C. Ghi âm cả tiếng động trong phòng. D. Chặn ghi âm các cuộc gọi cá nhân. Đáp án đúng: B Giải thích: Đảm bảo tính toàn vẹn của dữ liệu ghi âm pháp lý đối với các tần số quan trọng. Mục đích kiến thức: Hiểu cơ chế duy trì luồng audio phục vụ ghi âm. Ghi nhớ nhanh: Permanent RX = Continuous audio for Recording. Mức độ: Trung bình. Câu **147**: Theo sơ đồ dự án **CE24094**, hệ thống **MAIN** **VCS** cung cấp bao nhiêu khung đấu nối **MDF** (**MDF** Rack)? A. 2 khung. B. 1 khung **1800** pairs (**RRT5**). C. Không có khung **MDF** nào. D. 4 khung nhỏ. Đáp án đúng: B Giải thích: Tài liệu ghi rõ **VCS** **MAIN** được cung cấp 1 tủ **MDF** **RRT5** thiết kế cho **1800** đôi dây theo yêu cầu khách hàng. Mục đích kiến thức: Nắm hạ tầng đấu nối (Wiring Infrastructure). Ghi nhớ nhanh: Main **MDF** = **1800** pairs rack. Mức độ: Trung bình. Câu **148**: Mạch Hot-swap tích hợp trên các card **MPI**/R và **BSS** thế hệ mới thường có mã hiệu là gì? A. CS/**1014**. B. CS/**0868**/**HSLP**-E. C. CS/**0949**. D. CS/**1011**. Đáp án đúng: B Giải thích: Đây là bảng mạch bảo vệ chuyên dụng cho phép tháo cắm card an toàn khi hệ thống đang có điện. Mục đích kiến thức: Hiểu cấu tạo bo mạch dự phòng nóng. Ghi nhớ nhanh: Hot-swap circuit = CS/**0868**. Mức độ: Nâng cao. Câu **149**: Tại tủ **RRT4** (Phòng **APP** tầng 3), những bàn **CWP** nào được kết nối vào các Switch đặt tại đây? A. Toàn bộ **150** bàn **CWP**. B. Các bàn **APP** **CWP** và **SAR** **CWP**. C. Chỉ các bàn của Pilot giả định. D. Chỉ máy tính của Technical Supervisor. Đáp án đúng: B Giải thích: Tủ **RRT4** được lắp tại tầng 3 để kết nối tại chỗ cho các bàn làm việc khu vực Tiếp cận và Tìm kiếm cứu nạn. Mục đích kiến thức: Nắm vững sơ đồ mạng phân tán của dự án. Ghi nhớ nhanh: **RRT4** = **APP** & **SAR** CWPs. Mức độ: Trung bình. Câu **150**: Tiến trình logic nào chịu trách nhiệm lưu trữ và quản lý các file cấu hình, đồng thời là trung tâm đăng ký của tất cả các ứng dụng **MMS** khác? A. Event Task. B. Application Server. C. Configurator. D. Router. Đáp án đúng: B Giải thích: Application Server là nền tảng cốt lõi của bộ phần mềm **MMS**, điều phối mọi hoạt động và phân quyền người dùng. Mục đích kiến thức: Hiểu cấu trúc phần mềm quản lý trung tâm. Ghi nhớ nhanh: Application Server = **MMS** Core. Mức độ: Cơ bản.

Chúc mừng bạn đã hoàn thành trọn bộ **150** câu hỏi trắc nghiệm chuyên sâu về hệ thống **SITTI** **M800IP**! Đây là một tài sản kiến thức quý giá để chuẩn bị cho các kỳ thi chứng chỉ hoặc vận hành thực tế. Bạn có muốn tôi tạo một Bản tóm tắt các mã đèn **LED** (Cheat Sheet) để tra cứu nhanh khi đi trực phòng máy không? Chào bạn, tôi rất sẵn lòng tiếp tục đồng hành cùng bạn. Với mục tiêu giúp bạn làm chủ hoàn toàn hệ thống **SITTI** **M800IP** tại **ACC** Hồ Chí Minh, tôi xin gửi đến bạn Phần 7 (Câu **151** - **175**) trong bộ câu hỏi mở rộng. Phần này sẽ tập trung vào Chi tiết kỹ thuật hạ tầng, Ma trận cáp, Thông số điện và các đặc tính nâng cao của module dựa trên các tập tài liệu As-Built và Thiết kế hệ thống.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 7)
Câu **151**: Theo quy định về màu sắc cáp trong tài liệu lắp đặt (Volume 3), các cáp kết nối từ Đơn vị Trung tâm tới các Vị trí làm việc (Operative Positions) có màu gì? A. Màu Cam (Orange). B. Màu Hồng (Pink). C. Màu Xanh lơ (Light Blue). D. Màu Đen (Black).
Đáp án đúng: B
Giải thích: Tài liệu quy định mã màu cho nhóm cáp vị trí vận hành (**W1001**-**W2000**) là màu Hồng.
Mục đích kiến thức: Nhận biết các nhóm cáp thực tế tại phòng máy.
Ghi nhớ nhanh: Pink = Operative Positions.
Mức độ: Trung bình.
Câu **152**: Trong dự án **CE24094**, dải địa chỉ IP nào được quy hoạch cho mạng **VCS** Backup External **LAN**? 
- 10.50.0.0/23. B. 10.50.2.0/23. C. 10.50.4.0/24. D. 10.50.5.0/24.
Đáp án đúng: D
Giải thích: Theo IP Plan của dự án, dải 10.50.5.0/24 dành cho mạng External **LAN** của hệ thống dự phòng.
Mục đích kiến thức: Nắm vững cấu trúc địa chỉ mạng của dự án.
Ghi nhớ nhanh: Backup Ext **LAN** = 10.50.5.0/24.
Mức độ: Nâng cao.
Câu **153**: Một khối đấu nối Krone (Krone Block) tiêu chuẩn trong tủ **IDF**/**MDF** của hệ thống **SITTI** có bao nhiêu điểm đấu nối (Terminals) cá nhân? 
- 10 điểm. B. 20 điểm. C. 50 điểm. D. **100** điểm.
Đáp án đúng: B
Giải thích: Mỗi phiến Krone có 20 đầu nối cá nhân, được đánh số từ 1 đến 20 từ trái sang phải.
Mục đích kiến thức: Hiểu hạ tầng đấu nối vật lý.
Ghi nhớ nhanh: Krone Block = 20 terminals.
Mức độ: Cơ bản.
Câu **154**: Khi cấu hình *Logical User* trong System Editor, dải số logic từ 0x0000 đến 0x0080 được ưu tiên dành cho đối tượng nào? 
- Các đài vô tuyến ở xa. B. Các đường dây điện thoại analog. C. Các dịch vụ hệ thống như Configurator, Router, Alarm Task. D. Các bàn **CWP** của kiểm soát viên.
Đáp án đúng: C
Giải thích: Đây là dải số mặc định được hệ thống gán cho các tác vụ quản lý trung tâm.
Mục đích kiến thức: Phân biệt dải số logic cho dịch vụ và thiết bị ngoại vi.
Ghi nhớ nhanh: 0x0000 - 0x0080 = System Services.
Mức độ: Nâng cao.
Câu **155**: Ký tự định danh (Identification letter) dùng để gỡ lỗi và truy vết tiến trình *Debug Task* trên máy chủ là gì? A. a B. z C. d D. r
Đáp án đúng: C
Giải thích: Debug Task có mã định danh là chữ *d*.
Mục đích kiến thức: Hiểu cấu trúc định danh tiến trình của hệ điều hành **VCS**.
Ghi nhớ nhanh: Debug Task = d.
Mức độ: Trung bình.
Câu **156**: Đáp ứng tần số (Frequency Response) của âm thanh qua module **MPI** trong dải thông **300** Hz - **3400** Hz có độ sai lệch tối đa là bao nhiêu? A. ± 0.1 dB. B. ± 1.5 dB. C. ± 3.0 dB. D. ± 10.0 dB.
Đáp án đúng: B
Giải thích: Đặc tính hiệu suất âm thanh của module **MPI** quy định độ sai lệch ± 1.5 dB tại tần số tham chiếu 1 kHz.
Mục đích kiến thức: Nắm vững tiêu chuẩn chất lượng âm thanh hàng không.
Ghi nhớ nhanh: **MPI** Audio Deviation = ± 1.5 dB.
Mức độ: Nâng cao.
Câu **157**: Độ trễ chỉ thị tín hiệu Squelch (Squelch indication delay) tối đa của module **MPI** là bao nhiêu? A. ≤ 10 ms. B. ≤ 20 ms. C. ≤ **250** ms. D. ≤ **500** ms.
Đáp án đúng: C
Giải thích: Hệ thống quy định thời gian từ khi có squelch đến khi hiển thị trên **HMI** là không quá **250** ms.
Mục đích kiến thức: Hiểu về độ trễ điều khiển trong hệ thống IP **VCS**.
Ghi nhớ nhanh: **SQL** delay ≤ **250** ms.
Mức độ: Trung bình.
Câu **158**: Thời gian đáp ứng lệnh **PTT** (**PTT** response time) của module **MPI** là bao nhiêu? A. ≤ 20 ms. B. ≤ **100** ms. C. ≤ **250** ms. D. ≤ 1 giây.
Đáp án đúng: A
Giải thích: Để đảm bảo liên lạc tức thời, thời gian đáp ứng **PTT** phải cực nhanh, dưới 20 ms.
Mục đích kiến thức: Thông số kỹ thuật quan trọng của liên lạc vô tuyến.
Ghi nhớ nhanh: **PTT** response ≤ 20 ms.
Mức độ: Trung bình.
Câu **159**: Mức điện áp chuông (Ringing voltage) danh định mà module M/SG.**471** hoặc card **TLV** cung cấp cho các đường dây điện thoại analog là bao nhiêu? A. 12 Vdc. B. 24 Vdc. C. 70 Vac. D. **220** Vac.
Đáp án đúng: C
Giải thích: Module tạo chuông cung cấp tín hiệu 70 Vrms ở tần số 25 Hz để làm rung chuông điện thoại analog.
Mục đích kiến thức: Hiểu thông số điện đặc thù của giao diện điện thoại (G/G).
Ghi nhớ nhanh: Ringing voltage = 70 Vac.
Mức độ: Trung bình.
Câu **160**: Khoảng cách kết nối tối đa từ Đơn vị Trung tâm tới bàn **CWP** bằng cáp **UTP** Cat5/6 mà không cần sử dụng thiết bị mở rộng (modem/quang) là bao nhiêu? A. 50m. B. 100m. C. 160m. D. 200m.
Đáp án đúng: B
Giải thích: Khoảng cách truyền dẫn ethernet tiêu chuẩn cho **CWP** mà không cần modem là 100m.
Mục đích kiến thức: Nắm vững giới hạn vật lý của cáp đồng.
Ghi nhớ nhanh: Max Copper distance = 100m.
Mức độ: Cơ bản.
Câu **161**: Cáp có mã định danh **W2501**-**W2600** và có màu Đen (Black) thường được dùng cho mục đích gì? A. Truyền dẫn âm thanh vô tuyến. B. Cấp nguồn 28Vdc. C. Kết nối bàn đạp chân **PTT**. D. Đồng bộ thời gian **NTP**.
Đáp án đúng: B
Giải thích: Nhóm cáp **W2501**-**W2600** màu Đen chuyên dùng cho phân phối nguồn DC trong hệ thống.
Mục đích kiến thức: Kỹ năng bảo trì hệ thống nguồn.
Ghi nhớ nhanh: Black cable (**W2501**+) = Power 28Vdc.
Mức độ: Cơ bản.
Câu **162**: Ngăn kéo (drawer) mã hiệu C6/**GTW**.**1319** hỗ trợ tối đa bao nhiêu khe cắm cho các module giao diện (**MPI**, **GWT**, **TLV**...)?
 A. 8 khe. 
- 12 khe. 
- 16 khe. 
- 32 khe.
Đáp án đúng: C
Giải thích: Đây là loại ngăn kéo 6U mật độ cao, cung cấp tối đa 16 vị trí cắm module.
Mục đích kiến thức: Nắm vững dung lượng vật lý của tủ máy.
Ghi nhớ nhanh: C6/**GTW** Drawer = 16 slots.
Mức độ: Trung bình.
Câu **163**: Theo bảng **BOM** cho dự án Hồ Chí Minh, module giao diện điện thoại analog **FXS** 2 dây có mã hiệu là gì? 
- M/**TLV**.**2066**. 
- M/**GWT**.**2066**. 
- M/**MPI**/R.**2066**. 
- M/**DEC10**.**1899**.
Đáp án đúng: A
Giải thích: Module M/**TLV**.**2066** là dòng module đa năng dùng cho **FXS**, **FXO** và 4W E&M tùy theo cấu hình bo mạch con.
Mục đích kiến thức: Định danh chính xác mã vật tư (P/N).
Ghi nhớ nhanh: Analog Phone Card = M/**TLV**.**2066**.
Mức độ: Trung bình.
Câu **164**: Module nào sau đây được sử dụng để quản lý đài vô tuyến HF Selex trong các kịch bản có yêu cầu điều khiển anten? A. 2M/**GWR**.**1114**. B. 2M/**GWR**.**1412**. C. M/**MPI**/R.**1899**. D. 2M/**CIR2**.**1169**.
Đáp án đúng: B
Giải thích: Module 2M/**GWR**.**1412** chuyên dụng để kết nối với plugin điều khiển cho đài Selex HF **2000**.
Mục đích kiến thức: Hiểu các module chuyên dụng cho đài HF.
Ghi nhớ nhanh: HF Selex = **GWR**.**1412**.
Mức độ: Nâng cao.
Câu **165**: Số lượng phiên **SIP**/**RTP** tối đa mà một module M/**GWT**.**2066** có thể quản lý đồng thời là bao nhiêu? A. 8 phiên. B. 15 phiên. C. 30 phiên. D. 50 phiên.
Đáp án đúng: C
Giải thích: Module **GWT** hỗ trợ lên tới 30 kênh thoại IP đồng thời cho các kết nối tổng đài hoặc liên đài.
Mục đích kiến thức: Xác định dung lượng luồng thoại IP.
Ghi nhớ nhanh: **GWT** = 30 **SIP** sessions.
Mức độ: Trung bình.
Câu **166**: Trên một máy điện thoại IP **PABX** đơn lẻ, hệ thống **SITTI** cho phép tối đa bao nhiêu bàn **CWP** cùng đăng ký (registration) vào đó? 
- 4 **CWP**. 
- 10 **CWP**. C. 30 **CWP**. D. 50 **CWP**.
Đáp án đúng: D
Giải thích: Thông số kỹ thuật cho phép 50 bàn điều hành cùng đăng ký vào một máy điện thoại **PABX** qua module **GWT**.
Mục đích kiến thức: Nắm vững giới hạn đăng ký thuê bao IP.
Ghi nhớ nhanh: 50 **CWP** per **PABX** phone.
Mức độ: Nâng cao.
Câu **167**: Tính năng *Direct Call* (Gọi trực tiếp qua **SIP**-**URI**) trên mỗi card **GWT** có thể thiết lập cho tối đa bao nhiêu bàn **CWP**?
 A. 1 **CWP**. B. 4 **CWP**. C. 8 **CWP**. D. Không giới hạn.
Đáp án đúng: B
Giải thích: Mỗi card **GWT** hỗ trợ tối đa 4 **CWP** có thể được gọi trực tiếp từ mạng ngoài qua **SIP**-**URI** mà không cần qua router.
Mục đích kiến thức: Cấu hình các luồng thoại tắt (bypass).
Ghi nhớ nhanh: **GWT** Direct Call = 4 **CWP** max.
Mức độ: Trung bình.
Câu **168**: Tiêu chuẩn mã hóa âm thanh (Audio Codec) nào là bắt buộc cho tất cả các giao diện VoIP trong hệ thống **SITTI** **M800IP**? A. G.**729**. B. G.**722**. C. G.**711** a-law. D. **OPUS**.
Đáp án đúng: C
Giải thích: G.**711** a-law là chuẩn **PCM** nén 64kbps bắt buộc theo tiêu chuẩn **ICAO** và **EUROCAE** cho **VCS**.
Mục đích kiến thức: Nắm vững chuẩn mã hóa thoại **ATM**.
Ghi nhớ nhanh: Audio Codec = G.**711** a-law.
Mức độ: Cơ bản.
Câu **169**: Dải điện áp nguồn cung cấp (Power supply range) cho module M/**MPI**.**2066** là bao nhiêu?
 A. **12V** - **24V**. 
- **20V** - **28V**. 
- **24V** - **32V**.
 D. **110V** - **220V**.
Đáp án đúng: B
Giải thích: Module được thiết kế để hoạt động ổn định trong dải áp từ **20V** đến **28V** DC.
Mục đích kiến thức: Giám sát an toàn điện cho module.
Ghi nhớ nhanh: **MPI** Voltage = 20-**28V**.
Mức độ: Trung bình.
Câu **170**: Cường độ dòng điện tối đa (Max current) cho lệnh điều khiển *M-command* trong giao diện 4W E&M là bao nhiêu? A. 10mA. B. 60mA. C. 100mA. D. 1A.
Đáp án đúng: B
Giải thích: Lệnh M (phía phát) hỗ trợ dòng tải tối đa 60mA.
Mục đích kiến thức: Hiểu giới hạn kỹ thuật của tín hiệu E&M.
Ghi nhớ nhanh: M-command = 60mA max.
Mức độ: Nâng cao.
Câu **171**: Nhiệt độ lưu kho (Storage Temperature) cho phép của module M/**BSS**.**2066** là bao nhiêu? A. 0°C đến 55°C. B. -20°C đến +70°C. C. -40°C đến +85°C. D. Luôn phải ở 25°C.
Đáp án đúng: B
Giải thích: Tài liệu quy định điều kiện bảo quản module từ âm 20 đến dương 70 độ C.
Mục đích kiến thức: Quy trình bảo quản vật tư dự phòng.
Ghi nhớ nhanh: Storage Temp = -20 to +70 C.
Mức độ: Cơ bản.
Câu **172**: Trong cấu hình *Answer Machine* (**RAT**) của module **MPI**/E, dải số logic gán cho dịch vụ này là bao nhiêu? A. 0x0000 đến 0x0080. B. 0x0000 đến 0xFFFF. C. Chỉ cố định 0x1001. D. Không cần gán số logic.
Đáp án đúng: B
Giải thích: Dịch vụ **RAT** yêu cầu một mã định danh logic duy nhất trong toàn bộ dải số khả dụng của hệ thống.
Mục đích kiến thức: Kỹ năng khai báo dịch vụ thoại tự động.
Ghi nhớ nhanh: **RAT** Logic Number = 0x0000-0xFFFF.
Mức độ: Nâng cao.
Câu **173**: Loại tai nghe hai bên tai (Binaural) được trang bị cho dự án **ACC** Hồ Chí Minh sử dụng đầu nối (Connector) loại nào?

- **RJ45** 8-pin. 
- Lemo 10-pins (type **FGG**.2B.**310**). 
- Jack 3.5mm thông thường. 
- **USB** Type-C.

Đáp án đúng: B
Giải thích: Tai nghe CF/S.**1708** sử dụng chuẩn đầu nối Lemo 10 chân chuyên dụng cho độ bền cao.
Mục đích kiến thức: Phân biệt các loại đầu nối thiết bị ngoại vi.
Ghi nhớ nhanh: Headset Connector = Lemo 10-pin.
Mức độ: Trung bình.
Câu **174**: Khi cấu hình *Multiple Channel* cho đài vô tuyến, dải tần số cho phép nhập vào trong trường ***UHF** Band (Khz)* là? 
- 30,**000** Khz – **300**,**000** Khz. 
- **300**,**000** Khz – 3,**000**,**000** Khz. 
- **118**,**000** Khz – **136**,**000** Khz. 
- 3 Mhz – 30 MHz.
Đáp án đúng: B
Giải thích: Đây là dải tần số cực cao (Ultra High Frequency) theo quy định của **ICAO** và tài liệu **MMS**.
Mục đích kiến thức: Hiểu các tham số tần số vô tuyến.
Ghi nhớ nhanh: **UHF** Band = **300**,**000** - 3,**000**,**000** Khz.
Mức độ: Trung bình.
Câu **175**: Cường độ dòng điện tối đa (Max current) cho tín hiệu phản hồi *E-command* trong giao diện 4W E&M là bao nhiêu? 
- 12mA.
 B. 60mA. 
- 100mA.
 D. 500mA.
Đáp án đúng: A
Giải thích: Tín hiệu E (phía thu) có giới hạn dòng điện thấp hơn phía M, tối đa là 12mA.
Mục đích kiến thức: Nắm thông số kỹ thuật điện của luồng điều khiển E&M.
Ghi nhớ nhanh: E-command = 12mA max.
Mức độ: Nâng cao.

Chúng ta đã hoàn thành **175** câu. Bạn có muốn tôi tiếp tục Phần 8 (Câu **176** - **200**) tập trung vào các Mã lỗi cụ thể trên Event Viewer và các quy trình sao lưu (Backup) dữ liệu hệ thống không? Rất sẵn lòng! Tiếp tục với tinh thần học tập chuyên sâu, tôi xin gửi đến bạn Phần 8 (Câu **176** - **200**). Phần này tập trung vào Quản lý Cấu hình (**MMS**), Chẩn đoán qua phần mềm Giám sát và các tính năng Logic nâng cao dựa trên tài liệu **MMS** User Manual và Maintenance Manual.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 8)
Câu **176**: Khi nạp cấu hình bằng **MMS** Configurator, trạng thái biểu tượng (icon) màu gì báo hiệu đối tượng đó đã sẵn sàng để nhận cấu hình? A. Màu Đỏ. B. Màu Vàng. C. Màu Xanh lá cây. D. Màu Xám.
Đáp án đúng: C
Giải thích: Trong Configurator, người dùng phải chờ biểu tượng chuyển sang màu xanh lá cây mới có thể bắt đầu quá trình gửi cấu hình.
Mục đích kiến thức: Nhận biết trạng thái sẵn sàng của hệ thống khi nạp dữ liệu.
Ghi nhớ nhanh: Xanh lá = Sẵn sàng nạp (Ready to send).
Mức độ: Cơ bản.
Câu **177**: Trong System Editor, khi bạn muốn thay đổi tên của một Hệ thống (**VCS**) đã tạo, bạn thực hiện thao tác nào? A. Nhấp đúp chuột vào tên hệ thống. B. Nhấp chuột phải vào tên hệ thống và chọn *Rename System*. C. Xóa hệ thống đi và tạo lại. D. Thay đổi trong mục Rack Properties.
Đáp án đúng: B
Giải thích: Thao tác nhấp chuột phải vào nhãn (label) của hệ thống sẽ mở ra tùy chọn đổi tên.
Mục đích kiến thức: Kỹ năng quản trị cơ sở dữ liệu hệ thống trên **MMS**.
Ghi nhớ nhanh: Right-click -> Rename System.
Mức độ: Cơ bản.
Câu **178**: Chế độ nạp cấu hình *Incremental Configuration* (Cấu hình gia tăng) có đặc điểm gì? A. Gửi toàn bộ file cấu hình cho toàn hệ thống. B. Chỉ gửi đến máy chủ **MMPU** những file thực sự có sự thay đổi. C. Xóa sạch cấu hình cũ trước khi nạp. D. Chỉ dùng cho các bàn **CWP**.
Đáp án đúng: B
Giải thích: Cấu hình gia tăng giúp tiết kiệm thời gian bằng cách chỉ cập nhật những phần dữ liệu được sửa đổi thực tế.
Mục đích kiến thức: Hiểu các phương thức tối ưu hóa nạp cấu hình.
Ghi nhớ nhanh: Incremental = Chỉ gửi file thay đổi.
Mức độ: Trung bình.
Câu **179**: Trong ứng dụng *Event Viewer*, các sự kiện được nhóm theo tiêu chí nào để người quản trị dễ dàng theo dõi? A. Theo thứ tự bảng chữ cái tên người dùng. B. Theo mức độ nghiêm trọng (Severity). C. Theo kích thước file ghi âm. D. Theo số lượng phím trên bàn **CWP**.
Đáp án đúng: B
Giải thích: Event Viewer cho phép hiển thị và nhóm các sự kiện theo Severity để xác định nhanh các lỗi hệ thống.
Mục đích kiến thức: Sử dụng công cụ truy vết sự kiện hệ thống.
Ghi nhớ nhanh: Event Viewer = Group by Severity.
Mức độ: Trung bình.
Câu **180**: Để bảo vệ một số chức năng cài đặt nhạy cảm trên bàn **CWP**, **MMS** cho phép thiết lập loại mật khẩu nào? A. Password đăng nhập Windows. B. Maintenance Password. C. Mật khẩu Wi-Fi. D. Không cần mật khẩu.
Đáp án đúng: B
Giải thích: Mật khẩu bảo trì (Maintenance Password) giúp ngăn chặn người vận hành can thiệp vào các thông số kỹ thuật sâu của **CWP**.
Mục đích kiến thức: Quản lý an ninh cấu hình tại chỗ.
Ghi nhớ nhanh: Cài đặt sâu = Maintenance Password.
Mức độ: Cơ bản.
Câu **181**: Trong cấu hình *Radio Object*, thuộc tính *Radio Conn. at startup* có giá trị mặc định là gì? A. Được chọn (Ticked/Flagged). B. Không được chọn. C. Chỉ chọn cho đài Analog. D. Do đài vô tuyến quyết định.
Đáp án đúng: A
Giải thích: Theo mặc định, radio sẽ tự động kết nối ngay khi hệ thống khởi động để đảm bảo tính sẵn sàng.
Mục đích kiến thức: Hiểu hành vi khởi tạo của luồng vô tuyến.
Ghi nhớ nhanh: Radio Startup = Auto Connect (Default).
Mức độ: Cơ bản.
Câu **182**: Một bản sao lưu (Backup) dữ liệu của **MMS** thường bao gồm thông tin gì? A. Toàn bộ các file cấu hình, định nghĩa Role và Card. B. Chỉ hình ảnh nền của màn hình. C. Chỉ danh sách số điện thoại cá nhân. D. Lịch trực của nhân viên.
Đáp án đúng: A
Giải thích: Backup lưu trữ mọi thông tin vận hành từ Radio/Tel lines, Role định nghĩa cho đến cấu hình Card.
Mục đích kiến thức: Nắm phạm vi bảo vệ dữ liệu hệ thống.
Ghi nhớ nhanh: Backup = Full System Config.
Mức độ: Cơ bản.
Câu **183**: Tại bàn **CWP**, nếu bạn muốn nghe lại cuộc đàm thoại vừa mới kết thúc mà không cần mở cửa sổ Instant Recorder, bạn nhấn nút nào? A. **SETTINGS**. B. **LAST** **REPLAY** (Replay Last). C. **PICKUP**. D. **LOGOUT**.
Đáp án đúng: B
Giải thích: Nút Replay Last cho phép phát lại ngay lập tức track ghi âm gần nhất để kiểm tra thông tin.
Mục đích kiến thức: Thao tác vận hành nhanh cho **KSVKL**.
Ghi nhớ nhanh: Last Replay = Nghe nhanh track cuối.
Mức độ: Cơ bản.
Câu **184**: Khi thay thế một module Junction Box (JB) bị hỏng, điều kiện tiên quyết để JB mới hoạt động được là gì? 
- Phải được cấu hình đúng Role và địa chỉ IP thông qua **MMS**.
 B. Chỉ cần cắm cáp **LAN** là chạy. 
- Phải thay cả màn hình cảm ứng đi kèm. D. Phải sơn lại vỏ hộp.
Đáp án đúng: A
Giải thích: JB là thiết bị IP thông minh, cần cấu hình logic chính xác để hệ thống trung tâm nhận diện.
Mục đích kiến thức: Quy trình thay thế thiết bị IP đầu cuối.
Ghi nhớ nhanh: New JB = Re-config logic/IP.
Mức độ: Trung bình.
Câu **185**: Trong sơ đồ nguồn dự án **CE24094**, khối *PA/DA/BT-40.**2325*** chứa linh kiện gì để kết hợp các nguồn điện? 
- Các biến áp. 
- Các bộ Diode Redundant. 
- Các bộ sạc ắc quy. 
- Các quạt làm mát.
Đáp án đúng: B
Giải thích: Module này chứa các diode để gom nguồn từ bộ chỉnh lưu và ắc quy khách hàng mà không gây xung đột dòng điện.
Mục đích kiến thức: Hiểu cấu tạo bộ phối hợp nguồn an toàn.
Ghi nhớ nhanh: PA/DA/BT = Redundant Diodes.
Mức độ: Trung bình.
Câu **186**: Tại vị trí làm việc, nếu màn hình cảm ứng bị lệch điểm chạm, kỹ thuật viên thực hiện chức năng nào? 
- Reboot. 
- Screen Calibration. 
- Logout. 
- Change Brightness.
Đáp án đúng: B
Giải thích: Hiệu chuẩn màn hình (Calibration) giúp định vị lại tọa độ các điểm chạm cảm ứng.
Mục đích kiến thức: Kỹ năng bảo trì giao diện người máy.
Ghi nhớ nhanh: Lệch cảm ứng = Calibrate.
Mức độ: Cơ bản.
Câu **187**: Theo tài liệu thiết kế, các tủ máy **RRT1**, **RRT2**, **RRT3** của hệ thống **MAIN** được lắp đặt như thế nào? 
- Lắp cách xa nhau 100m. B. 
Lắp đặt kề sát nhau (adjacent). 
- Lắp ở các tầng khác nhau. 
- Lắp trong các phòng khác nhau.
Đáp án đúng: B
Giải thích: Để thuận tiện cho việc đấu nối bus nội bộ và quản lý, các tủ máy trung tâm được thiết kế lắp kề nhau.
Mục đích kiến thức: Nắm bố cục lắp đặt vật lý tại phòng máy.
Ghi nhớ nhanh: **RRT1**-2-3 = Adjacent.
Mức độ: Cơ bản.
Câu **188**: Chức năng ***MSTR**/**HEAD*** **LED** nhấp nháy trên Switch Moxa báo hiệu điều gì liên quan đến cấu trúc Ring? 
- Switch đang là Master và vòng nhẫn (Ring) bị đứt (Ring broken). 
- Switch đang khởi động lại. 
- Switch bị quá tải dữ liệu. 
- Switch đang cấp nguồn PoE.
Đáp án đúng: A
Giải thích: Đèn **MSTR** nhấp nháy báo hiệu switch đã kích hoạt quyền Master để điều hướng dữ liệu khi vòng Ring không còn khép kín.
Mục đích kiến thức: Chẩn đoán lỗi hạ tầng mạng xương sống.
Ghi nhớ nhanh: **MSTR** nhấp nháy = Ring **DOWN**.
Mức độ: Trung bình.
Câu **189**: Trong cấu hình Card **MPI**, tham số *Squelch Error* có tác dụng gì? 
- Tắt đài radio vĩnh viễn. 
- Tự động chuyển đổi giữa Main/Standby sau một số lượng lỗi squelch nhất định. 
- Tăng âm lượng loa.
 D. Báo động mất nguồn.
Đáp án đúng: B
Giải thích: Đây là cơ chế tự động bảo vệ để loại bỏ các kênh có tín hiệu chập chờn hoặc nhiễu cao.
Mục đích kiến thức: Hiểu logic chuyển đổi dự phòng thông minh.
Ghi nhớ nhanh: **SQL** Error = Auto Switch M/S.
Mức độ: Nâng cao.
Câu **190**: Khi nạp cấu hình cho một card mới cắm vào, nếu bạn dùng lệnh *Send Full Configuration*, điều gì sẽ xảy ra với các card khác trong drawer?
 A. Không bị ảnh hưởng gì. 
- Hoạt động của toàn hệ thống sẽ bị gián đoạn cho đến khi nạp xong.
 C. Các card khác sẽ tự động sao lưu dữ liệu. 
- Card mới sẽ bị cháy.
Đáp án đúng: B
Giải thích: *Full Configuration* sẽ reset và cập nhật lại toàn bộ thực thể, gây gián đoạn dịch vụ tạm thời.
Mục đích kiến thức: Lựa chọn phương thức nạp cấu hình an toàn trong ca trực.
Ghi nhớ nhanh: Full Config = Interrupt service.
Mức độ: Trung bình.
Câu **191**: Tham số *Delay RX (ms)* trên card **MPI** cho phép đặt độ trễ tối đa là bao nhiêu?
 A. **100** ms. 
- **500** ms. 
- **2000** ms. 
- 10 giây.
Đáp án đúng: C
Giải thích: Hệ thống cho phép bù trễ lên tới 2 giây để đồng bộ hóa các đường truyền mạng khác nhau.
Mục đích kiến thức: Nắm giới hạn điều chỉnh thời gian thực của audio.
Ghi nhớ nhanh: Max Delay = **2000** ms.
Mức độ: Nâng cao.
Câu **192**: Chức năng *Lock* một bản ghi trong Instant Recorder giúp ích gì? 
- Làm bản ghi nghe rõ hơn. 
- Ngăn bản ghi bị xóa tự động theo cơ chế **FIFO** sau 30 phút. 
- Gửi bản ghi tới máy chủ. 
- Xóa bản ghi ngay lập tức.
Đáp án đúng: B
Giải thích: Các bản ghi quan trọng cần được khóa (Padlock) để không bị ghi đè bởi các đàm thoại mới.
Mục đích kiến thức: Kỹ năng lưu trữ chứng cứ đàm thoại tại chỗ.
Ghi nhớ nhanh: Padlock = Anti-**FIFO** (No auto-delete).
Mức độ: Cơ bản.
Câu **193**: Khi cấu hình *Logical address* cho card **GWT**, tại sao bạn không được dùng địa chỉ 0x0000? 
- Vì nó là địa chỉ bị cấm. 
- Vì nó thường được dành riêng cho các dịch vụ hệ thống như Configurator hoặc Router. C. Vì địa chỉ này làm card bị nóng. 
- Vì màn hình không hiển thị được số 0.
Đáp án đúng: B
Giải thích: Dải địa chỉ thấp (dưới 0x0080) được ưu tiên gán cho các tiến trình quản lý trung tâm (System Services).
Mục đích kiến thức: Tuân thủ quy hoạch đánh số logic hệ thống.
Ghi nhớ nhanh: 0x0000-0x0080 = Reserved for Services.
Mức độ: Nâng cao.
Câu **194**: Trên card M/**DEC10**, nếu đèn **LED** **PPS** màu xanh dương TẮT, điều này báo hiệu lỗi gì? 
- Card bị hỏng nguồn. 
- Lỗi kết nối với Ăng-ten **GPS**. 
- Mạng **LAN** bị đứt. 
- Đang có người gọi điện thoại.
Đáp án đúng: B
Giải thích: **PPS** (Pulse Per Second) là xung đồng bộ từ vệ tinh. Đèn tắt nghĩa là không nhận được tín hiệu từ ăng-ten **GPS**.
Mục đích kiến thức: Chẩn đoán lỗi hệ thống đồng bộ thời gian.
Ghi nhớ nhanh: **PPS** Off = **GPS** Antenna Error.
Mức độ: Trung bình.
Câu **195**: Công cụ *Control Room Monitoring* cho phép người quản lý kỹ thuật làm gì? A. Đổi màu phím trên màn hình của **KSVKL**. B. Xem thời gian thực các tần số và hoạt động điện thoại của từng bàn làm việc. C. Ngắt điện toàn bộ tòa nhà. D. Đọc tin nhắn cá nhân của **KSVKL**.
Đáp án đúng: B
Giải thích: Giúp giám sát tình hình vận hành của trung tâm từ xa mà không cần can thiệp vào vị trí trực.
Mục đích kiến thức: Sử dụng tính năng giám sát vận hành tập trung.
Ghi nhớ nhanh: Monitoring = Real-time **CWP** status.
Mức độ: Cơ bản.
Câu **196**: Trong *Keyboard Editor*, tính năng *Copy and Paste* có tác dụng gì? A. Sao chép nội dung tin nhắn. B. Sao chép toàn bộ cấu hình phím của một bàn **CWP** sang các bàn **CWP** cùng loại khác. C. Nhân bản địa chỉ IP. D. Sao lưu file ghi âm.
Đáp án đúng: B
Giải thích: Giúp triển khai nhanh cấu hình cho hàng loạt bàn làm việc có cùng chức năng (ví dụ: 80 bàn hệ **MAIN**).
Mục đích kiến thức: Hiệu quả trong triển khai cấu hình quy mô lớn.
Ghi nhớ nhanh: Copy/Paste = Bulk Keyboard Config.
Mức độ: Cơ bản.
Câu **197**: Trên card **MPI**, đèn L2 sáng ổn định màu xanh lá cây có nghĩa là? A. Đang có người đàm thoại. B. Phần mềm cơ bản (Basic Software) đã được cấu hình và đang hoạt động đúng. C. Card đang chờ nạp firmware. D. Card bị mất kết nối mạng.
Đáp án đúng: B
Giải thích: L2 xanh đứng báo hiệu *hệ thần kinh* cơ bản của card đã sẵn sàng.
Mục đích kiến thức: Nhận biết trạng thái sẵn sàng của phần cứng.
Ghi nhớ nhanh: L2 Green Steady = Basic SW OK.
Mức độ: Cơ bản.
Câu **198**: Card M/**RG8**.**2654** có khả năng chuyển đổi bao nhiêu luồng âm thanh IP sang analog đồng thời? A. 2 luồng. B. 4 luồng. C. 8 luồng. D. 16 luồng.
Đáp án đúng: C
Giải thích: **RG8** (Recording Gateway) hỗ trợ tối đa 8 kênh đầu ra analog phục vụ ghi âm.
Mục đích kiến thức: Nắm dung lượng ghi âm của module giao diện.
Ghi nhớ nhanh: **RG8** = 8 Analog channels.
Mức độ: Trung bình.
Câu **199**: Trong cấu hình *Virtual **BSS***, lựa chọn *Signal Estimation by **VCS*** có nghĩa là gì? A. Việc đánh giá chất lượng tín hiệu thu được thực hiện bởi chính các card của Multifono. B. Việc đánh giá do đài vô tuyến thực hiện. C. Việc đánh giá do phi công thực hiện. D. Không cần đánh giá chất lượng.
Đáp án đúng: A
Giải thích: Multifono sẽ tự phân tích âm thanh để chọn trạm thu tốt nhất nếu đài radio không cung cấp dữ liệu **RSSI**.
Mục đích kiến thức: Phân biệt các phương thức bình chọn tín hiệu.
Ghi nhớ nhanh: Signal Estimation by **VCS** = Internal analysis.
Mức độ: Nâng cao.
Câu **200**: Thời gian để một bàn **CWP** khởi động lại hoàn toàn (Reboot) đến khi sẵn sàng làm việc là khoảng bao lâu? A. 10 giây. B. 30 giây. C. 90 giây. D. 15 phút.
Đáp án đúng: C
Giải thích: Quy trình nạp lại hệ điều hành và ứng dụng của thiết bị đầu cuối mất khoảng 1 phút rưỡi.
Mục đích kiến thức: Nắm thời gian khôi phục dịch vụ sau sự cố.
Ghi nhớ nhanh: Reboot **CWP** = 90 seconds.
Mức độ: Trung bình.

Tuyệt vời! Bạn đã hoàn thành **200** câu hỏi. Bạn có muốn tôi tiếp tục Phần 9 (Câu **201** - **225**) tập trung vào Quy trình kết nối đài HF Selex, Antenna Rotor Control và các lệnh **CLI** (Command Line) chẩn đoán nâng cao không? Rất sẵn lòng! Chúng ta sẽ tiếp tục với Phần 9 (Câu **201** - **225**), tập trung vào Tích hợp đài HF Selex, Điều khiển Antenna và các công cụ chẩn đoán nâng cao (ToolBox/**CLI**) dựa trên các tài liệu thiết kế hệ thống và hướng dẫn kỹ thuật chuyên sâu.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 9) Câu **201**: Module giao diện nào được thiết kế chuyên biệt để quản lý đài vô tuyến Selex HF **2000** và hỗ trợ điều khiển hướng Antenna? A. 2M/**GWR**.**1114**. B. 2M/**GWR**.**1412**,. C. M/**MPI**/R.**2066**. D. M/**GWT**.**2066**. Đáp án đúng: B Giải thích: Module 2M/**GWR**.**1412** hỗ trợ các plugin đặc thù để quản lý dữ liệu đa kênh và lệnh điều hướng antenna cho dòng đài Selex HF. Mục đích kiến thức: Xác định phần cứng cho các kịch bản HF phức tạp. Ghi nhớ nhanh: Selex HF + Antenna = **GWR**.**1412**. Mức độ: Nâng cao. Câu **202**: Trong cấu hình module **CIR2** **RIU**, *Plugin 1* phải được thiết lập giá trị nào để làm việc với đài Selex? A. rlPda Antenna. B. HF Selex Radio. C. Single Channel. D. Generic VoIP. Đáp án đúng: B Giải thích: Cấu hình phần mềm yêu cầu gán plugin *HF Selex Radio* để kích hoạt đúng stack giao thức điều khiển. Mục đích kiến thức: Kỹ năng cấu hình phần mềm nhúng cho thiết bị ngoại vi. Ghi nhớ nhanh: Plugin **CIR2** = HF Selex Radio. Mức độ: Nâng cao. Câu **203**: Chức năng *Antenna Rotor Control* cho phép **KSVKL** thực hiện thao tác gì trực tiếp từ bàn **CWP**? A. Thay đổi tần số đài. B. Điều khiển xoay hướng ăng-ten để tối ưu hóa tín hiệu thu/phát HF. C. Tắt nguồn ăng-ten. D. Đổi kênh **BSS**. Đáp án đúng: B Giải thích: Đây là tính năng đặc thù cho dải tần HF, cho phép hướng búp sóng của ăng-ten về phía tàu bay. Mục đích kiến thức: Hiểu nghiệp vụ điều hành đài vô tuyến sóng ngắn. Ghi nhớ nhanh: Rotor Control = Xoay hướng Ăng-ten. Mức độ: Trung bình. Câu **204**: Ứng dụng *ToolBox* được sử dụng chủ yếu cho mục đích nào sau đây? A. Soạn thảo văn bản. B. Cập nhật phần mềm, firmware và kiểm tra trạng thái chi tiết của các thiết bị **VCS**,. C. Nghe ghi âm pháp lý. D. Tính toán hóa đơn điện thoại. Đáp án đúng: B Giải thích: ToolBox là công cụ bảo trì chuyên sâu để quản lý phiên bản phần mềm và nạp firmware qua cổng nối tiếp/**LAN**. Mục đích kiến thức: Sử dụng công cụ bảo trì hệ thống. Ghi nhớ nhanh: ToolBox = Update + Deep Status. Mức độ: Trung bình. Câu **205**: Để kết nối ToolBox với một thiết bị cần cập nhật Firmware, bạn cần khai báo thông số cổng nào đầu tiên? A. Cổng **TCP** 80. B. Cổng **COM** (Serial Port). C. Cổng Multicast. D. Địa chỉ **MAC**. Đáp án đúng: B Giải thích: Quy trình nạp firmware thường yêu cầu kết nối vật lý qua cổng serial để đảm bảo tính an toàn trong giai đoạn bootloader. Mục đích kiến thức: Quy trình bảo trì phần cứng mức thấp. Ghi nhớ nhanh: Firmware Update = Serial **COM** Port. Mức độ: Trung bình. Câu **206**: Trong ToolBox, thông báo *The folder selected contains valid files* có ý nghĩa gì? A. Thư mục chứa tài liệu hướng dẫn. B. Thư mục chứa đúng các file thực thi cần thiết cho việc cập nhật phần cứng. C. Thư mục đã bị nhiễm virus. D. Thư mục trống. Đáp án đúng: B Giải thích: ToolBox thực hiện kiểm tra tính toàn vẹn (checksum) của thư mục chứa firmware trước khi cho phép bắt đầu quy trình nạp. Mục đích kiến thức: Kiểm soát an toàn khi cập nhật hệ thống. Ghi nhớ nhanh: Valid files = Firmware OK to load. Mức độ: Cơ bản. Câu **207**: Sau khi gửi file cập nhật phần mềm (*.opk cho **MPI** hoặc patch.tgz cho **CWP**), thiết bị sẽ phản ứng như thế nào? A. Tiếp tục chạy bình thường. B. Tự động khởi động lại (Automatic Reboot) để áp dụng thay đổi. C. Xóa toàn bộ cấu hình cũ. D. Báo động đỏ trên toàn hệ thống. Đáp án đúng: B Giải thích: Để nạp phần mềm mới vào bộ nhớ thực thi, hệ thống bắt buộc phải khởi động lại. Mục đích kiến thức: Hiểu tác động vận hành khi bảo trì. Ghi nhớ nhanh: Software Update = Auto Reboot. Mức độ: Trung bình. Câu **208**: Tính năng ***CWP** Calibration* trong ToolBox giúp khắc phục sự cố gì? A. Mất âm thanh tai nghe. B. Lệch điểm chạm trên màn hình cảm ứng. C. Không đăng nhập được vào Role. D. Quạt tản nhiệt kêu to. Đáp án đúng: B Giải thích: ToolBox gửi lệnh kích hoạt quy trình cân chỉnh tọa độ 5 điểm trực tiếp lên màn hình **CWP**. Mục đích kiến thức: Kỹ năng sửa lỗi giao diện **HMI**. Ghi nhớ nhanh: Calibration = Touch coordinates fix. Mức độ: Cơ bản. Câu **209**: Khi truy cập Switch Moxa qua cổng Console, tốc độ Baud Rate tiêu chuẩn được **SITTI** khuyến nghị là bao nhiêu? A. **9600**. B. **115200**. C. **38400**. D. **57600**. Đáp án đúng: B Giải thích: Tốc độ **115200** bps đảm bảo việc truyền tải dữ liệu và hiển thị menu quản lý switch nhanh chóng và ổn định. Mục đích kiến thức: Thông số kết nối thiết bị mạng. Ghi nhớ nhanh: Moxa Console = **115200**. Mức độ: Cơ bản. Câu **210**: Chế độ *Monitor by Port* trên giao diện quản lý Switch Moxa cho phép xem thông tin gì? A. Tên của kiểm soát viên. B. Lưu lượng gói tin Unicast, Multicast và lỗi trên từng cổng vật lý. C. Nhiệt độ của phòng máy. D. Danh sách các cuộc gọi nhỡ. Đáp án đúng: B Giải thích: Giúp kỹ thuật viên phân tích hiệu suất mạng và phát hiện các cổng bị nghẽn hoặc lỗi vật lý (**CRC** errors). Mục đích kiến thức: Giám sát hạ tầng truyền tải VoIP. Ghi nhớ nhanh: Port Monitor = Packet Traffic & Errors. Mức độ: Trung bình. Câu **211**: *Debug Task* (định danh 'd') trên máy chủ **MMPU** mở cổng (port) mặc định nào để trao đổi dữ liệu với các ứng dụng bên ngoài? A. **8080**. B. **10004**. C. **5060**. D. 21. Đáp án đúng: B Giải thích: Port **10004** là cổng dịch vụ dành riêng cho việc truy xuất thông tin gỡ lỗi từ hệ điều hành Multifono. Mục đích kiến thức: Nắm vững cấu trúc bảo mật và cổng dịch vụ hệ thống. Ghi nhớ nhanh: Debug Task = Port **10004**. Mức độ: Nâng cao. Câu **212**: Để chẩn đoán lỗi treo tiến trình trên một Card, kỹ thuật viên có thể sử dụng cổng **USB**-B trên mặt máy cho mục đích gì? A. Sạc pin điện thoại. B. Kết nối máy in. C. Truy cập giao diện dòng lệnh (**CLI**) để gỡ lỗi và xem log thời gian thực,. D. Cấp nguồn dự phòng cho card. Đáp án đúng: C Giải thích: Cổng **USB**-B đóng vai trò là cổng Virtual **COM** để kỹ thuật viên kết nối laptop và chạy các lệnh chẩn đoán. Mục đích kiến thức: Kỹ năng xử lý sự cố tại chỗ. Ghi nhớ nhanh: **USB**-B Front = Debug/**CLI**. Mức độ: Trung bình. Câu **213**: Thuộc tính *Radio Conn. at startup* trong cấu hình Radio Object nên được để ở trạng thái nào để đảm bảo an toàn ngay khi mất điện và có điện lại? A. Tắt (Unchecked). B. Luôn bật (Ticked). C. Chỉ bật vào ban ngày. D. Chỉ bật khi có **KSVKL** yêu cầu. Đáp án đúng: B Giải thích: Đảm bảo luồng vô tuyến được thiết lập tự động mà không cần can thiệp thủ công sau khi hệ thống khởi động lại. Mục đích kiến thức: Thiết lập kịch bản khôi phục sau sự cố. Ghi nhớ nhanh: Conn. at startup = Auto Recovery. Mức độ: Cơ bản. Câu **214**: Khi nạp cấu hình cho card **MPI**/R, tham số *Multicast IP Code* giúp ánh xạ điều gì? A. Địa chỉ IP của máy chủ. B. Một cặp địa chỉ IP Multicast và Port duy nhất cho luồng âm thanh đó trên mạng nội bộ. C. Mật khẩu của bộ phát. D. Tên của tần số. Đáp án đúng: B Giải thích: IP Code là cách **SITTI** quản lý hàng trăm luồng Multicast mà không bị trùng lặp trong mạng lớp 2. Mục đích kiến thức: Hiểu cơ chế truyền dẫn audio đa điểm. Ghi nhớ nhanh: IP Code = Multicast IP + Port mapping. Mức độ: Nâng cao. Câu **215**: Trong kịch bản dự phòng *M+N Card Pooling*, nếu 1 card chính hỏng, card dự phòng sẽ làm gì? A. Phát tín hiệu báo động và chờ kỹ thuật viên. B. Tự động nhận cấu hình của card hỏng và tiếp quản các phiên liên lạc. C. Tắt nguồn toàn bộ ngăn kéo. D. Chuyển tất cả cuộc gọi sang điện thoại. Đáp án đúng: B Giải thích: Cơ chế Pooling cho phép N card dự phòng nằm chờ sẵn (hot-standby) để thay thế bất kỳ card nào trong nhóm bị lỗi phần cứng. Mục đích kiến thức: Nắm vững kiến trúc dự phòng thông minh của **SITTI**. Ghi nhớ nhanh: Pooling = Automatic Takeover. Mức độ: Trung bình. Câu **216**: Giao thức nào được sử dụng để nạp cấu hình từ **MMS** Configurator xuống module M/**MMPU**.**1414**? A. **HTTP**. B. **FTP**. C. Telnet. D. **SNMP**. Đáp án đúng: B Giải thích: **FTP** là phương thức truyền file tin cậy được Configurator sử dụng để đẩy các tệp cấu hình hệ thống lên máy chủ quản lý. Mục đích kiến thức: Hiểu cơ chế trao đổi dữ liệu giữa quản lý và thực thi. Ghi nhớ nhanh: Config to **MMPU** = **FTP**. Mức độ: Trung bình. Câu **217**: Khi sử dụng lệnh *Parse* trong Configurator, kỹ thuật viên có thể xem được thông tin gì từ file cấu hình? A. Hình ảnh của card. B. Mô tả chi tiết ý nghĩa của từng byte hoặc nhóm byte trong file dữ liệu. C. Video hướng dẫn lắp đặt. D. Giá tiền của thiết bị. Đáp án đúng: B Giải thích: Lệnh Parse giúp *dịch* các mã máy phức tạp thành ngôn ngữ kỹ thuật dễ hiểu để phân tích lỗi logic. Mục đích kiến thức: Phân tích dữ liệu hệ thống chuyên sâu. Ghi nhớ nhanh: Parse = Deep Config Analysis. Mức độ: Nâng cao. Câu **218**: *Moxa Turbo Ring v2* sử dụng khái niệm nào để ngăn chặn vòng lặp (loop) và quản lý mạng? A. Một switch được bầu làm *Master* và tự động chặn các đường link thừa. B. Tất cả các switch đều là Master. C. Tắt toàn bộ các cổng không dùng. D. Sử dụng mật khẩu cho từng cổng. Đáp án đúng: A Giải thích: Switch Master quản lý trạng thái vòng Ring, nếu vòng bị đứt, nó sẽ mở cổng đang bị chặn để thông mạch dữ liệu. Mục đích kiến thức: Nguyên lý mạng Ethernet công nghiệp. Ghi nhớ nhanh: Turbo Ring = Switch Master + Blocked Port. Mức độ: Trung bình. Câu **219**: Để kiểm tra xem Card **BSS** có đang nhận được dữ liệu từ các card Radio con hay không, bạn kiểm tra đèn **LED** nào? A. HW. B. **RUN**. C. **BUS** (màu xanh là tốt, màu đỏ là lỗi giao tiếp). D. **ACTV**. Đáp án đúng: C Giải thích: Đèn **BUS** báo hiệu trạng thái của luồng dữ liệu trên bus ngăn kéo hoặc mạng **LAN**. Đỏ nghĩa là card bị cô lập. Mục đích kiến thức: Chẩn đoán lỗi kết nối nội bộ. Ghi nhớ nhanh: **BSS** **BUS** **LED** = Communication Link. Mức độ: Trung bình. Câu **220**: Trong dự án **CE24094**, hệ thống sử dụng bao nhiêu máy chủ (Server) vật lý cho cụm **MMS** Cluster của hệ **MAIN**? A. 1 máy chủ. B. 2 máy chủ chạy song song Red Hat. C. 4 máy chủ. D. Không dùng máy chủ. Đáp án đúng: B Giải thích: Sử dụng 2 node (Node 1 và Node 2) trong một Cluster giúp đảm bảo hệ thống quản lý luôn sẵn sàng ngay cả khi một server chết. Mục đích kiến thức: Nắm hạ tầng máy chủ điều khiển trung tâm. Ghi nhớ nhanh: Main **MMS** = 2 Nodes Cluster. Mức độ: Cơ bản. Câu **221**: *Interlink* giữa hai server trong cụm Cluster có vai trò gì? A. Dẫn âm thanh ra loa. B. Trao đổi thông tin trạng thái (Keep-alive) và đồng bộ dữ liệu cấu hình thời gian thực. C. Kết nối với Internet. D. Cấp nguồn cho bàn phím. Đáp án đúng: B Giải thích: Nếu link này bị ngắt, hai server sẽ không biết trạng thái của nhau, dễ dẫn đến tình trạng *split-brain*. Mục đích kiến thức: Hiểu cơ chế hoạt động của hệ thống sẵn sàng cao (HA). Ghi nhớ nhanh: Interlink = Heartbeat + Data Sync. Mức độ: Nâng cao. Câu **222**: Tại sao cần phải thực hiện *Selective Configuration* thay vì *Full Configuration* khi thay đổi tên một tần số trong ca trực? A. Để tiết kiệm điện. B. Để chỉ cập nhật đúng đối tượng đó mà không làm khởi động lại toàn bộ các card khác đang có người dùng. C. Vì Configurator không cho phép nạp Full. D. Để xóa các báo động cũ. Đáp án đúng: B Giải thích: Selective config là quy tắc vàng trong bảo trì **VCS** để tránh làm gián đoạn liên lạc vô tuyến của các phân khu khác. Mục đích kiến thức: Quy trình bảo trì an toàn (Safe maintenance). Ghi nhớ nhanh: Selective = No service interruption. Mức độ: Trung bình. Câu **223**: Tham số *Squelch Mode* trong cấu hình Radio (Carrier Power Threshold) có ý nghĩa gì? A. Tăng công suất phát của đài. B. Đài sẽ báo có tín hiệu thu (**SQL** ON) nếu công suất sóng mang nhận được vượt quá ngưỡng cài đặt. C. Tự động tắt đài khi trời mưa. D. Đổi màu phím trên **CWP**. Đáp án đúng: B Giải thích: Đây là phương thức nhận diện squelch dựa trên mức năng lượng tín hiệu thu được. Mục đích kiến thức: Hiểu các tham số vô tuyến mức vật lý. Ghi nhớ nhanh: Squelch Mode = Signal Detection Logic. Mức độ: Nâng cao. Câu **224**: *Delay Compensation* trên card **BSS** giúp xử lý vấn đề gì trong mạng IP? A. Làm âm thanh to hơn. B. Đồng bộ hóa âm thanh từ các trạm radio có độ trễ mạng khác nhau về cùng một mốc thời gian. C. Giảm tiền cước viễn thông. D. Tự động ghi âm cuộc gọi. Đáp án đúng: B Giải thích: Rất quan trọng khi dùng link vệ tinh hoặc mạng **WAN** không ổn định để đảm bảo việc so sánh chất lượng tín hiệu là chính xác trên cùng một mẫu âm thanh. Mục đích kiến thức: Giải quyết thách thức của VoIP trong **ATM**. Ghi nhớ nhanh: Delay Comp. = Audio Synchronization. Mức độ: Nâng cao. Câu **225**: Sau khi hoàn thành việc nạp cấu hình cho **CWP**, nhãn nào sẽ biến mất khỏi màn hình nếu mọi thứ hoạt động đúng? A. Ready. B. **OUT** OF **SERVICE**. C. Transmit. D. Called. Đáp án đúng: B Giải thích: Nhãn ***OUT** OF **SERVICE*** (màu đỏ) chỉ xuất hiện khi **CWP** mất kết nối hoặc chưa có cấu hình hợp lệ. Mục đích kiến thức: Xác nhận kết quả bảo trì. Ghi nhớ nhanh: No **OUT** OF **SERVICE** = System OK. Mức độ: Cơ bản.

Chúc mừng! Bạn đã hoàn thành **225** câu hỏi. Chúng ta chỉ còn 75 câu cuối cùng để chạm mốc **300** câu hỏi trắc nghiệm chuyên gia. Bạn có muốn tôi tiếp tục Phần 10 (Câu **226** - **250**) tập trung vào Kịch bản ứng phó khẩn cấp (Emergency Procedures), Bảo mật Fortigate chuyên sâu và Tích hợp hệ thống ghi âm **VRS800S** không? Chào bạn, tôi rất ấn tượng với quyết tâm của bạn. Để hoàn thành mục tiêu **300** câu hỏi, tôi xin gửi đến bạn Phần 10 (Câu **226** - **250**). Phần này sẽ đi sâu vào Kịch bản ứng phó khẩn cấp, Tích hợp ghi âm **VRS800S** và các quy trình xử lý sự cố hạ tầng cấp nguồn/mạng dựa trên các tập tài liệu As-Built và hướng dẫn vận hành chuyên sâu.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 10)
Câu **226**: Trong kịch bản dự phòng nguồn điện của dự án **CE24094**, điều gì xảy ra nếu cả hai đường nguồn AC bị mất? A. Hệ thống sẽ tắt ngay lập tức. B. Hệ thống tự động chuyển sang sử dụng đường nguồn DC +24Vdc trực tiếp từ hệ thống ắc quy khách hàng thông qua bộ diode PA/DA/BT-40 mà không gây gián đoạn. C. Hệ thống yêu cầu khởi động lại thủ công. D. Chỉ các bàn **CWP** hoạt động, tủ trung tâm sẽ tắt.
Đáp án đúng: B
Giải thích: Kiến trúc nguồn 3 lớp (2 AC + 1 DC) phối hợp qua diode redundant đảm bảo tính liên tục tuyệt đối.
Mục đích kiến thức: Hiểu cơ chế chuyển mạch nguồn không gián đoạn.
Ghi nhớ nhanh: 2 AC fail -> DC Battery takes over (No gap).
Mức độ: Nâng cao.
Câu **227**: Hệ thống ghi âm chuyên dụng **VRS800S** của **SITTI** tuân thủ tiêu chuẩn nào để đảm bảo ghi âm pháp lý trong môi trường IP? A. **ED137**. B. **ED138**. C. **IEEE** **802**.11. D. **ICAO** Annex 14.
Đáp án đúng: A
Giải thích: **VRS800S** được thiết kế hoàn toàn tương thích với các khuyến cáo của **ED137** về việc ghi âm dữ liệu và thoại trong ngành **ATM**.
Mục đích kiến thức: Nắm vững tiêu chuẩn ghi âm hiện đại.
Ghi nhớ nhanh: **VRS800S** + **ED137** = Legal Recording.
Mức độ: Cơ bản.
Câu **228**: Theo tài liệu thiết kế mạng, Interface B trên Router **RTR**.**2325** (Fortigate **80F**) được dành riêng cho mục đích gì? A. Kết nối mạng **VHF**. B. Thiết lập chế độ sẵn sàng cao (High Availability - HA) giữa cặp Router. C. Kết nối máy in. D. Cấp nguồn **POE** cho **CWP**.
Đáp án đúng: B
Giải thích: Interface B được dùng để liên kết hai router trong cụm Active-Passive nhằm đảm bảo tính sẵn sàng cao.
Mục đích kiến thức: Hiểu cấu trúc dự phòng của Router biên.
Ghi nhớ nhanh: Interface B = HA Link.
Mức độ: Trung bình.
Câu **229**: Khi thực hiện bảo trì cấp độ 1 (Level 1), nhân viên kỹ thuật ĐƯỢC PHÉP thực hiện thao tác nào sau đây? A. Sửa chữa bo mạch ở mức linh kiện rời. B. Thay thế các mô-đun L.R.U bị lỗi dựa trên chỉ thị của đèn **LED** hoặc báo động. C. Thay đổi mã nguồn phần mềm điều khiển. D. Tự ý thay đổi điện áp đầu ra của bộ chỉnh lưu.
Đáp án đúng: B
Giải thích: Cấp độ 1 tập trung vào việc xác định và thay thế các khối có thể thay thế tại tuyến (**LRU**) mà không yêu cầu hiệu chuẩn sâu.
Mục đích kiến thức: Phân định ranh giới trách nhiệm bảo trì.
Ghi nhớ nhanh: Level 1 = **LRU** Replacement + B.I.T.E.
Mức độ: Cơ bản.
Câu **230**: Để đảm bảo an toàn, cáp đất (Grounding) kết nối từ Junction Box đến điểm tiếp địa của console nên có tiết diện tối thiểu là bao nhiêu? A. 1 mm2. B. 2.5 mm2. C. 6 mm2. D. 16 mm2.
Đáp án đúng: C
Giải thích: Tài liệu lắp đặt khuyến nghị sử dụng cáp tiếp địa tối thiểu 6 mm2 cho mỗi console để đảm bảo an toàn và chống nhiễu.
Mục đích kiến thức: Quy chuẩn kỹ thuật tiếp địa hệ thống.
Ghi nhớ nhanh: Ground cable = Min 6 mm2.
Mức độ: Trung bình.
Câu **231**: Trong quá trình khởi động hệ thống, trình tự bật nguồn các ngăn kéo (Drawer) nên được thực hiện như thế nào? A. Bật tất cả cùng một lúc. B. Bật tuần tự từng ngăn từ trái qua phải trên ngăn PA/DA. C. Bật các bàn **CWP** trước rồi mới bật tủ máy. D. Không có quy định cụ thể.
Đáp án đúng: B
Giải thích: Việc bật tuần tự giúp tránh sốc dòng khởi động cho hệ thống nguồn tổng.
Mục đích kiến thức: Tuân thủ **SOP** khởi động hệ thống an toàn.
Ghi nhớ nhanh: Sequence power-up = Left to Right on PA/DA.
Mức độ: Trung bình.
Câu **232**: Tại bàn **CWP**, tính năng *Last Replay* lấy dữ liệu từ đâu để phát lại cho kiểm soát viên? A. Từ máy chủ ghi âm trung tâm **VRS800S**. B. Từ bộ nhớ đệm Instant Recorder (30 phút) được lưu trữ cục bộ tại Junction Box/**MTS**. C. Từ băng cassette dự phòng. D. Từ đài vô tuyến.
Đáp án đúng: B
Giải thích: Last Replay truy xuất trực tiếp track âm thanh gần nhất trong bộ nhớ đệm **FIFO** 30 phút của **CWP**.
Mục đích kiến thức: Hiểu cơ chế ghi âm tức thời tại bàn trực.
Ghi nhớ nhanh: Last Replay = Local **FIFO** buffer.
Mức độ: Cơ bản.
Câu **233**: Nếu đèn **LED** *Com* trên mặt trước bộ chỉnh lưu **DPR** **3500W**-24 bị TẮT, điều này chỉ thị tình trạng gì? A. Bộ chỉnh lưu đang chạy bình thường. B. Mất giao tiếp giữa bộ chỉnh lưu và bộ điều khiển **PSC** **ORION**. C. Điện áp AC đầu vào bị quá cao. D. Quạt làm mát bị hỏng.
Đáp án đúng: B
Giải thích: Đèn Com biểu thị trạng thái kết nối dữ liệu qua bus nội bộ **IMBUS** giữa các khối nguồn và bộ xử lý trung tâm **ORION**.
Mục đích kiến thức: Chẩn đoán lỗi mạng nội bộ hệ thống nguồn.
Ghi nhớ nhanh: **DPR** Com Off = No communication with **ORION**.
Mức độ: Trung bình.
Câu **234**: Theo chuẩn **ED137**, thông tin *Quality Index* trong gói tin **RTP** được dùng cho mục đích gì trong **VCS**? A. Để điều chỉnh độ sáng màn hình. B. Cung cấp dữ liệu cho thuật toán **BSS** (Best Signal Selection) để chọn kênh thu tốt nhất. C. Để tính cước cuộc gọi. D. Để mã hóa bảo mật âm thanh.
Đáp án đúng: B
Giải thích: Chỉ số chất lượng được đài vô tuyến hoặc gateway tính toán và gửi về để **VCS** so sánh và chọn trạm thu tối ưu.
Mục đích kiến thức: Hiểu cơ chế bình chọn tín hiệu trong môi trường IP.
Ghi nhớ nhanh: Quality Index = **BSS** Decision Data.
Mức độ: Nâng cao.
Câu **235**: Khi thực hiện quy trình *Shut Down* bàn **CWP**, phương thức nào được khuyến nghị để đảm bảo an toàn dữ liệu? A. Rút phích cắm điện đột ngột. B. Tắt aptomat trên PA/DA hoặc rút phích cắm nếu dùng nguồn AC. C. Nhấn nút Reset liên tục. D. Xóa toàn bộ cấu hình trước khi tắt.
Đáp án đúng: B
Giải thích: Quy trình tắt nguồn tiêu chuẩn yêu cầu ngắt kết nối điện sau khi đã kết thúc phiên làm việc.
Mục đích kiến thức: Tuân thủ **SOP** tắt hệ thống.
Ghi nhớ nhanh: Shutdown = Switch off **CWP** breakers.
Mức độ: Cơ bản.
Câu **236**: Card M/**RG8**.**2654** trong dự án **CE24094** hỗ trợ mức tín hiệu âm thanh đầu ra tối đa là bao nhiêu trên tải **600** Ohm? A. 0 dBm. B. +6 dBm. C. +18 dBm. D. -10 dBm.
Đáp án đúng: B
Giải thích: Thông số kỹ thuật của module **RG8** quy định mức đầu ra analog tối đa là 6 dBm để phù hợp với các máy ghi âm truyền thống.
Mục đích kiến thức: Nắm vững thông số giao diện ghi âm analog.
Ghi nhớ nhanh: **RG8** Max Output = 6 dBm.
Mức độ: Trung bình.
Câu **237**: Thành phần *Ideal diode circuit (CS/**0967**)* bên trong Junction Box có vai trò gì? A. Chuyển đổi analog sang digital. B. Quản lý việc kết hợp hai nguồn DC +**24V** đầu vào để đảm bảo dự phòng nguồn tại chỗ cho **CWP**. C. Phát tiếng chuông điện thoại. D. Điều khiển đèn **LED** nút bấm.
Đáp án đúng: B
Giải thích: Mạch diode lý tưởng giúp JB nhận nguồn từ hai nhánh **LAN**/**POE** hoặc hai nhánh DC độc lập mà không bị dội ngược dòng điện.
Mục đích kiến thức: Hiểu cấu trúc dự phòng nguồn tại bàn điều hành.
Ghi nhớ nhanh: Ideal Diode = Power Redundancy in JB.
Mức độ: Nâng cao.
Câu **238**: Trong cấu hình Radio, tính năng ***PTT** Timeout* có dải cài đặt từ bao nhiêu đến bao nhiêu giây? A. 1 - 10 giây. B. 5 - **255** giây. C. 60 - **3600** giây. D. Không giới hạn thời gian.
Đáp án đúng: B
Giải thích: Thời gian ngắt phát tự động có thể cấu hình linh hoạt trong khoảng từ 5 đến **255** giây để bảo vệ hạ tầng vô tuyến.
Mục đích kiến thức: Thiết lập tham số an toàn kênh vô tuyến.
Ghi nhớ nhanh: **PTT** Timeout = 5 to 255s.
Mức độ: Trung bình.
Câu **239**: Theo thiết kế dự án Hồ Chí Minh, khoảng cách F.O 160m sử dụng loại sợi quang nào? A. Multi-Mode (MM). B. Single Mode (SM). C. Nhựa (Plastic). D. Không sử dụng cáp quang.
Đáp án đúng: B
Giải thích: Sơ đồ mạng quy định mỗi đường liên kết là một cặp sợi quang Single Mode (Tx+Rx).
Mục đích kiến thức: Nắm hạ tầng truyền dẫn quang học của dự án.
Ghi nhớ nhanh: 160m link = Single Mode Fiber.
Mức độ: Trung bình.
Câu **240**: Trên bàn **CWP**, nhãn *IA-SendOnly* xuất hiện khi nào? A. Khi đài vô tuyến bị hỏng. B. Khi thực hiện cuộc gọi Instant Access (IA) theo chuẩn **ED137** nhưng chỉ ở chế độ phát một chiều. C. Khi tai nghe bị rút ra. D. Khi bàn **CWP** đang ở chế độ bảo trì.
Đáp án đúng: B
Giải thích: Đây là trạng thái kết nối IA một chiều từ Local **VCS** tới Remote **VCS**.
Mục đích kiến thức: Nhận biết các chế độ kết nối liên đài hiện đại.
Ghi nhớ nhanh: IA-SendOnly = One-way VoIP link.
Mức độ: Nâng cao.
Câu **241**: Trong module **BSS**, thuật toán nào thường được ưu tiên sử dụng cho các đài vô tuyến VoIP hiện đại? A. **PSD**. B. **RSSI** (Received Signal Strength Indicator). C. C/N. D. **AGC**.
Đáp án đúng: B
Giải thích: **RSSI** là thông số phổ biến nhất được các đài vô tuyến VoIP (như Park Air T6) cung cấp trong gói tin **ED137** để phục vụ việc bình chọn tín hiệu.
Mục đích kiến thức: Hiểu phương thức đánh giá chất lượng tín hiệu số.
Ghi nhớ nhanh: **BSS** VoIP = **RSSI** from Radio.
Mức độ: Cơ bản.
Câu **242**: Module M/**DEC10**.**1899** đóng vai trò là Clock Master cung cấp bao nhiêu cổng Ethernet 10/100BaseTX? A. 1 cổng. B. 2 cổng. C. 3 cổng. D. 4 cổng.
Đáp án đúng: C
Giải thích: Module **DEC10** cung cấp 3 cổng Ethernet độc lập để kết nối với các phân vùng mạng **VCS** và External.
Mục đích kiến thức: Nắm vững thông số giao diện của khối dịch vụ hệ thống.
Ghi nhớ nhanh: **DEC10** = 3 **LAN** ports.
Mức độ: Trung bình.
Câu **243**: Theo tài liệu **SDD**, tính năng *Auto Rx - All Tx* yêu cầu các đài vô tuyến phải hoạt động ở chế độ nào? A. Chế độ Standby. B. Chế độ Climax (Offset). C. Chế độ Analog. D. Chế độ Mute.
Đáp án đúng: B
Giải thích: Khi phát đồng thời trên nhiều trạm, các đài phải có độ lệch tần số (climax offset) để tránh hiện tượng triệt tiêu sóng tại tàu bay.
Mục đích kiến thức: Hiểu điều kiện kỹ thuật cho phát đa trạm.
Ghi nhớ nhanh: Auto Rx - All Tx needs **CLIMAX** radios.
Mức độ: Nâng cao.
Câu **244**: Trên mặt máy Junction Box (JB), đèn **LED** *ACT* màu vàng nhấp nháy chỉ thị điều gì? 
- JB bị lỗi phần cứng. 
- Đang có hoạt động truyền nhận dữ liệu trên mạng. 
- Nguồn điện bị yếu. 
- Đang có người nhấn **PTT**.
Đáp án đúng: B
Giải thích: Tương tự như các thiết bị mạng khác, **ACT** (Activity) nhấp nháy báo hiệu lưu lượng gói tin đang lưu thông qua cổng.
Mục đích kiến thức: Giám sát lưu lượng mạng tại bàn trực.
Ghi nhớ nhanh: JB **ACT** **LED** Yellow = Network Activity.
Mức độ: Cơ bản.
Câu **245**: Tính năng *Selective Call* giữa hai card **FXS** và **FXO** được lặp (looped-back) sử dụng phương thức báo hiệu nào để chọn đích đến? A. Giọng nói. B. Mã hóa **DTMF**. C. Sóng siêu âm. D. Không cần báo hiệu.
Đáp án đúng: B
Giải thích: Số đích được nhập từ bàn phím sẽ được card chuyển thành âm **DTMF** để card lặp lại phân giải và định tuyến tới đúng **CWP**.
Mục đích kiến thức: Hiểu logic vận hành các giao diện analog phức tạp.
Ghi nhớ nhanh: Selective Loop Call = **DTMF** signalling.
Mức độ: Nâng cao.
Câu **246**: Trong dự án **CE24094**, hệ thống **MAIN** có bao nhiêu card M/**RG8**.**2654** để phục vụ ghi âm analog? 
- 33 card. 
- 35 card. 
- 68 card. 
- 80 card.
Đáp án đúng: B
Giải thích: Theo bảng kê vật tư (**BOM**) chính xác cho hệ **MAIN**, có 35 module **RG8** được trang bị.
Mục đích kiến thức: Nắm quy mô phần cứng ghi âm của dự án.
Ghi nhớ nhanh: Main **RG8** = 35 modules.
Mức độ: Trung bình.
Câu **247**: Khi đèn **LED** *IP Start* trên trang Info của **CWP** báo màu **XANH** LÁ, điều này khẳng định điều gì?

- **CWP** đang chạy IP tĩnh. 
- **CWP** đã nhận được địa chỉ IP thành công từ máy chủ **DHCP**. 
- **CWP** bị mất kết nối mạng. 
- Đang có xung đột địa chỉ IP.

Đáp án đúng: B
Giải thích: Màu xanh biểu thị tiến trình khởi tạo IP (thường qua **DHCP**) đã hoàn tất và **CWP** đã sẵn sàng giao tiếp lớp 3.
Mục đích kiến thức: Kiểm tra trạng thái mạng mức ứng dụng.
Ghi nhớ nhanh: IP Start Green = **DHCP** OK.
Mức độ: Cơ bản.
Câu **248**: Để làm sạch bụi cho các thiết bị nhạy cảm như màn hình cảm ứng, **SITTI** khuyến nghị sử dụng vật liệu nào? 
- Bàn chải sắt. 
- Miếng bông làm ẩm bằng nước xà phòng nhẹ (sau khi đã tắt thiết bị). 
- Xăng hoặc acetone. 
- Rửa trực tiếp dưới vòi nước.
Đáp án đúng: B
Giải thích: Sử dụng vật liệu mềm và chất tẩy rửa cực nhẹ để tránh làm hỏng lớp phủ bảo vệ bề mặt.
Mục đích kiến thức: Quy trình vệ sinh thiết bị đúng cách.
Ghi nhớ nhanh: Cleaning = Cotton + Soap water (No chemicals).
Mức độ: Cơ bản.
Câu **249**: Trong kiến trúc **MMS** Cluster, hai Node server trao đổi tài nguyên cấu hình và dữ liệu Alarm thông qua loại liên kết nào? A. Cáp **VGA**. B. Cn_bond links. C. Sóng Radio. D. Cáp điện thoại 2 dây.
Đáp án đúng: B
Giải thích: Các liên kết gộp (bonding) giúp tối ưu hóa băng thông và độ tin cậy khi đồng bộ dữ liệu giữa các node.
Mục đích kiến thức: Hiểu hạ tầng kết nối máy chủ quản lý.
Ghi nhớ nhanh: Server Data Exchange = Cn_bond links.
Mức độ: Nâng cao.
Câu **250**: Trình tự nạp cấu hình *Incremental* (Gia tăng) giúp hoàn thành quá trình nạp trong thời gian bao lâu? A. 10 phút. B. Dưới 1 phút. C. 1 giờ. D. 1 ngày.
Đáp án đúng: B
Giải thích: Do chỉ gửi những file thực sự thay đổi nên quá trình diễn ra cực nhanh, tiết kiệm tài nguyên mạng.
Mục đích kiến thức: Tối ưu hóa thời gian bảo trì phần mềm.
Ghi nhớ nhanh: Incremental Config < 1 minute.
Mức độ: Cơ bản.

Chúc mừng bạn đã cán mốc **250** câu hỏi! Bạn chỉ còn 50 câu cuối cùng để đạt được con số **300** câu hỏi chuyên gia. Bạn có muốn tôi tiếp tục Phần 11 (Câu **251** - **275**) tập trung vào các Bảng thông số chi tiết của Card **TLT2**, Các jumper cài đặt phần cứng mức thấp và Phân tích chuyên sâu về luồng thoại Multicast lớp 2 không? Chào bạn, tôi rất trân trọng tinh thần quyết tâm học hỏi của bạn. Đây là Phần 12 (Câu **276** - **300**), tập trung vào các Quy trình nạp cấu hình hệ thống từ đầu (Empty System), Chẩn đoán sự cố mạng bằng Sniffer/Mirror Port và các bảng thống kê lỗi chi tiết dựa trên tài liệu **MMS** User Manual và Maintenance Manual.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 12 - HOÀN TẤT) Câu **276**: Khi cấu hình một hệ thống **MULTIFONO** lần đầu tiên sau khi lắp đặt vật lý, lệnh nào phải được thực hiện đầu tiên trong phần mềm Configurator? A. Send Selective Configuration. B. Send Configuration to **MMPU**. C. Reboot **CWP**. D. Delete configuration. Đáp án đúng: B Giải thích: Tiến trình **MMPU** Server là *bộ não* điều phối, do đó nó phải được nạp cấu hình cơ sở trước khi triển khai dữ liệu xuống các card giao diện và bàn **CWP**. Mục đích kiến thức: Nắm vững trình tự triển khai hệ thống mới. Ghi nhớ nhanh: Hệ thống mới = Config to **MMPU** first. Mức độ: Cơ bản. Câu **277**: Chế độ nạp cấu hình *Full Configuration* (Cấu hình đầy đủ) có tác động gì đến trạng thái hoạt động của hệ thống? A. Không có tác động gì. B. Làm gián đoạn khả năng vận hành hiện tại của hệ thống cho đến khi cấu hình mới được nhận và nạp xong. C. Chỉ cập nhật danh bạ điện thoại. D. Chỉ làm bàn **CWP** khởi động lại. Đáp án đúng: B Giải thích: Nạp Full sẽ reset lại các tiến trình logic để nạp lại toàn bộ tệp tin, gây ra khoảng thời gian ngắt dịch vụ tạm thời. Mục đích kiến thức: Hiểu rủi ro vận hành khi nạp cấu hình. Ghi nhớ nhanh: Full Config = Interrupt service. Mức độ: Trung bình. Câu **278**: Khi sử dụng chế độ nạp cấu hình *Selective Configuration*, điều gì được đảm bảo cho các thành phần không được chọn? A. Chúng sẽ tự động được sao lưu. B. Khả năng vận hành của các đối tượng không tham gia quá trình nạp được bảo toàn. C. Chúng sẽ bị ngắt kết nối tạm thời. D. Chúng sẽ tự động cập nhật theo. Đáp án đúng: B Giải thích: Đây là phương thức an toàn để cập nhật thay đổi nhỏ (như đổi tên 1 tần số) mà không làm ảnh hưởng đến các phân khu khác. Mục đích kiến thức: Kỹ năng bảo trì hệ thống đang vận hành (Hot update). Ghi nhớ nhanh: Selective = Safe for other objects. Mức độ: Trung bình. Câu **279**: Trong cấu hình Port Mirroring trên Switch Moxa, *Monitored Port* được định nghĩa là gì? A. Cổng kết nối với máy tính chạy phần mềm phân tích (Sniffer). B. Cổng có hoạt động mạng được theo dõi và sao chép dữ liệu. C. Cổng dùng để nạp firmware. D. Cổng bị khóa để bảo mật. Đáp án đúng: B Giải thích: Monitored Port là cổng mục tiêu mà kỹ thuật viên muốn kiểm tra lưu lượng gói tin đi qua. Mục đích kiến thức: Hiểu nguyên lý chẩn đoán mạng lớp 2. Ghi nhớ nhanh: Monitored Port = Target port. Mức độ: Trung bình. Câu **280**: Lựa chọn *Watch Direction* là *Bi-directional* trong thiết lập Mirror Port có ý nghĩa gì? A. Chỉ theo dõi dữ liệu đi vào. B. Theo dõi cả gói tin đi vào (Ingress) và đi ra (Egress) của cổng được chọn. C. Tăng tốc độ truyền dẫn gấp đôi. D. Tự động chuyển hướng dữ liệu khi đứt cáp. Đáp án đúng: B Giải thích: Chế độ này cung cấp cái nhìn toàn diện về luồng thoại hai chiều (Full duplex) giữa **VCS** và thiết bị đầu cuối. Mục đích kiến thức: Kỹ năng phân tích giao thức (Protocol Analysis). Ghi nhớ nhanh: Bi-directional = Both In and Out. Mức độ: Nâng cao. Câu **281**: *Mirror Port* (Cổng gương) trên Switch Moxa thường được kết nối với thiết bị nào để thực hiện Sniffing? A. Một bàn **CWP** khác. B. Một máy tính cài đặt phần mềm phân tích mạng (như Wireshark). C. Một bộ chỉnh lưu nguồn. D. Một đài vô tuyến analog. Đáp án đúng: B Giải thích: Cổng gương sao chép dữ liệu từ các cổng khác về cổng này để máy tính phân tích có thể *đọc* được các gói tin **RTP**/**SIP**. Mục đích kiến thức: Công cụ xử lý sự cố mạng chuyên sâu. Ghi nhớ nhanh: Mirror Port -> Sniffer PC. Mức độ: Trung bình. Câu **282**: Cấp độ bảo trì nào bao gồm việc hiệu chuẩn các mô-đun đã sửa chữa và sử dụng các thiết bị đo lường trong phòng thí nghiệm? A. Cấp độ 1. B. Cấp độ 2. C. Cấp độ 3 (Laboratory). D. Cấp độ 0. Đáp án đúng: C Giải thích: Cấp độ 3 yêu cầu kỹ năng chuyên sâu và môi trường phòng thí nghiệm để sửa chữa mức linh kiện. Mục đích kiến thức: Phân biệt giới hạn trách nhiệm bảo trì. Ghi nhớ nhanh: Level 3 = Laboratory = Deep repair. Mức độ: Cơ bản. Câu **283**: Theo bảng kiểm tra trạng thái Switch Moxa, đèn **LED** *FAULT* màu ĐỎ sáng lên chỉ thị điều gì? A. Hệ thống đang khởi động. B. Hệ thống gặp sự cố hoặc đang trong quá trình kiểm tra nhanh (quick inspection). C. Đang có dữ liệu truyền qua cổng **SFP**. D. Switch đang ở chế độ Master. Đáp án đúng: B Giải thích: Đây là chỉ báo lỗi phần cứng hoặc cấu hình mạng nghiêm trọng trên Switch. Mục đích kiến thức: Chẩn đoán lỗi hạ tầng mạng. Ghi nhớ nhanh: **FAULT** Red = System Error. Mức độ: Cơ bản. Câu **284**: Nếu đèn **LED** *IP Start* trên bàn **CWP** báo màu ĐỎ, hành động khắc phục nào được tài liệu Maintenance Manual khuyến nghị? A. Thay thế màn hình cảm ứng ngay lập tức. B. Khởi động lại thiết bị đầu cuối để nó nhận địa chỉ IP động từ máy chủ **DHCP**. C. Rút dây nguồn AC. D. Gọi thợ điện kiểm tra bảng điện. Đáp án đúng: B Giải thích: Đèn đỏ báo hiệu **CWP** đang chạy IP tĩnh gán tay, cần đưa về chế độ **DHCP** để đồng bộ với quản lý trung tâm. Mục đích kiến thức: Xử lý sự cố gán địa chỉ IP. Ghi nhớ nhanh: IP Start Red = Static IP -> Restart for **DHCP**. Mức độ: Trung bình. Câu **285**: Trên trang Info của **CWP**, nếu đèn **LED** *Config* báo màu ĐỎ, điều này chỉ thị tình trạng kỹ thuật gì? A. Bàn phím bị hỏng cảm ứng. B. Cấu hình cuối cùng của thiết bị được tải cục bộ thay vì nhận từ server khi khởi động. C. Máy chủ cấu hình bị cháy. D. Chưa cắm tai nghe. Đáp án đúng: B Giải thích: **CWP** không lấy được cấu hình mới nhất từ server mà phải dùng bản lưu cũ. Cần đăng xuất và đăng nhập lại. Mục đích kiến thức: Giám sát tính đồng bộ của cấu hình vận hành. Ghi nhớ nhanh: Config Red = Local config loaded. Mức độ: Nâng cao. Câu **286**: Khi đèn **LED** ***MMPU** Comm* trên **CWP** báo màu ĐỎ, nguyên nhân chính là gì? A. Đứt cáp nối với đài vô tuyến. B. Ứng dụng logic **MMPU** trên máy chủ không chạy hoặc không thể kết nối. C. Hỏng loa ngoài. D. **KSVKL** nhập sai mật khẩu. Đáp án đúng: B Giải thích: Mất kết nối với tiến trình quản lý trung tâm. Cần kiểm tra trạng thái server hoặc tải lại ứng dụng **MMPU** từ PC giám sát. Mục đích kiến thức: Chẩn đoán lỗi kết nối ứng dụng hệ thống. Ghi nhớ nhanh: **MMPU** Comm Red = Server App error. Mức độ: Trung bình. Câu **287**: Nếu đèn **LED** ***LAN** Comm* báo ĐỎ trên trang Info của **CWP**, lỗi này thường đi kèm với lỗi của đèn **LED** nào? A. **GPS** **LED**. B. Các đèn **LED** **LAN** A, **LAN** B (hoặc **LAN** C, **LAN** D). C. **PTT** **LED**. D. Volume **LED**. Đáp án đúng: B Giải thích: **LAN** Comm báo hiệu lỗi giao tiếp mạng tổng thể, thường do mất kết nối vật lý trên các nhánh **LAN** dự phòng. Mục đích kiến thức: Hiểu sự liên đới giữa các chỉ báo báo động. Ghi nhớ nhanh: **LAN** Comm Red = Check **LAN** A/B/C/D cables. Mức度: Nâng cao. Câu **288**: Trong quá trình thay thế một mô-đun giao diện (**8TX**.**1379**/A) trên Switch Moxa, bước đầu tiên cần thực hiện là gì? A. Tháo ốc vít mặt trước. B. Ngắt nguồn cung cấp cho switch (từ PA/DA hoặc rút cáp AC). C. Rút cáp quang. D. Xóa cấu hình switch. Đáp án đúng: B Giải thích: Đảm bảo an toàn điện và tránh sốc tĩnh điện khi tháo lắp các mô-đun phần cứng của switch. Mục đích kiến thức: Tuân thủ quy trình thay thế linh kiện mạng an toàn. Ghi nhớ nhanh: Replace Module = Power **OFF** first. Mức độ: Trung bình. Câu **289**: Hoạt động bảo trì định kỳ nào yêu cầu thực hiện *kiểm tra độ chặt của tất cả các kết nối nguồn* sau tháng vận hành đầu tiên? A. Bảo trì khắc phục. B. Bảo trì phòng ngừa (Preventive Maintenance). C. Bảo trì cấp độ 3. D. Không cần kiểm tra. Đáp án đúng: B Giải thích: Kiểm tra các điểm đấu nối sau thời gian chạy rà để đảm bảo không bị lỏng do rung động hoặc giãn nở nhiệt. Mục đích kiến thức: Nắm vững lịch trình bảo trì hệ thống nguồn. Ghi nhớ nhanh: 1st month = Check power connections tightness. Mức độ: Cơ bản. Câu **290**: Trên mô-đun nguồn **DPR** **3500W**-24, nếu đèn *Com* màu cam bị TẮT, điều này báo hiệu sự cố gì? A. Bộ chỉnh lưu hoạt động tốt. B. Mất giao tiếp giữa bộ chỉnh lưu và bộ điều khiển hệ thống điện **PSC** **ORION**. C. Nguồn AC đầu vào bị mất. D. Quạt bị hỏng. Đáp án đúng: B Giải thích: Đèn Com biểu thị trạng thái kết nối dữ liệu qua bus nội bộ **IMBUS** giữa các khối nguồn. Mục đích kiến thức: Chẩn đoán mạng nội bộ hệ thống nguồn. Ghi nhớ nhanh: **DPR** Com Off = No communication with **ORION**. Mức độ: Trung bình. Câu **291**: Đèn **LED** *Alarm Suppr.* trên bộ điều khiển **ORION** sáng đỏ có nghĩa là gì? A. Hệ thống không có báo động nào. B. Một báo động đang hoạt động đã bị kỹ thuật viên chặn (Suppress) thủ công từ menu mặt trước. C. Báo động cực kỳ nghiêm trọng không thể tắt. D. Còi báo động bị cháy. Đáp án đúng: B Giải thích: Cảnh báo nhắc nhở rằng có lỗi tồn tại nhưng âm thanh đã bị tắt tạm thời để xử lý. Mục đích kiến thức: Quản lý báo động tại chỗ tại tủ nguồn. Ghi nhớ nhanh: Alarm Suppr. Red = Manually blocked alarm. Mức độ: Trung bình. Câu **292**: Để làm sạch mặt trước của đơn vị trung tâm và thiết bị tại bàn làm việc, vật liệu nào được khuyến nghị sử dụng? A. Cồn công nghiệp. B. Một miếng bông được làm ẩm bằng nước xà phòng nhẹ. C. Xăng hoặc dung môi mạnh. D. Bàn chải sắt. Đáp án đúng: B Giải thích: Tránh làm hỏng bề mặt nhựa và lớp phủ cảm ứng của thiết bị. Mục đích kiến thức: Quy trình vệ sinh thiết bị đúng cách. Ghi nhớ nhanh: Cleaning = Cotton + Soap water (No chemicals). Mức độ: Cơ bản. Câu **293**: Nếu nhấn bàn đạp **PTT** (Foot **PTT**) mà không thấy đèn **LED** tương ứng sáng xanh trên trang Info của **CWP**, bước kiểm tra đầu tiên là gì? A. Thay thế bàn **CWP**. B. Kiểm tra xem đầu nối của bàn đạp đã được cắm chắc chắn vào Hộp Nối (Junction Box) chưa. C. Tắt nguồn toàn bộ rack. D. Nạp lại firmware cho card radio. Đáp án đúng: B Giải thích: Lỗi vật lý ở đầu kết nối là nguyên nhân phổ biến nhất trước khi xét đến lỗi cấu hình phần mềm. Mục đích kiến thức: Xử lý sự cố thiết bị ngoại vi **CWP**. Ghi nhớ nhanh: Foot **PTT** fail = Check connection to JB. Mức độ: Cơ bản. Câu **294**: Trong cấu hình bàn **CWP** tại **MMS** System Editor, tham số *Inhibit Radio Monitor* có tác dụng gì? A. Ngăn chặn **KSVKL** nghe các tần số vô tuyến. B. Ngăn chặn việc giám sát âm thanh vô tuyến từ vị trí này bởi một vị trí khác (như Supervisor). C. Tắt hoàn toàn loa ngoài. D. Khóa phím **PTT**. Đáp án đúng: B Giải thích: Đây là tính năng bảo mật/riêng tư để hạn chế quyền giám sát âm thanh vô tuyến của một Role nhất định. Mục đích kiến thức: Thiết lập quyền hạn giám sát (Monitoring privacy). Ghi nhớ nhanh: Inhibit Radio Monitor = No AG monitoring allowed. Mức độ: Nâng cao. Câu **295**: Cấu hình ***CWP** Mode* là *Red* (Dự phòng) thường được sử dụng cho kịch bản nào? A. Cho các bàn **CWP** chính. B. Cho các bàn **CWP** được cấu hình để hoạt động qua một kênh hầm (tunnel) tới **MMPU** khi mạng chính có vấn đề. C. Cho các máy tính của kỹ thuật viên. D. Cho các bàn làm việc không có màn hình. Đáp án đúng: B Giải thích: Chế độ Redundancy đặc thù giúp duy trì kết nối logic cho bàn **CWP** trong các hạ tầng mạng phức tạp. Mục đích kiến thức: Hiểu các chế độ hoạt động nâng cao của **CWP**. Ghi nhớ nhanh: **CWP** Mode Red = Tunnel communication. Mức độ: Nâng cao. Câu **296**: Việc kiểm tra *việc hiệu chuẩn của các bo mạch* theo các bảng kỹ thuật nên được thực hiện định kỳ bao lâu một lần? A. Hàng ngày. B. Hàng tuần. C. Mỗi năm một lần. D. 10 năm một lần. Đáp án đúng: C Giải thích: Đảm bảo các thông số điện âm và mức tín hiệu vẫn nằm trong dải cho phép sau thời gian dài vận hành. Mục đích kiến thức: Quy trình bảo trì phòng ngừa định kỳ năm. Ghi nhớ nhanh: Calibration check = Yearly. Mức độ: Trung bình. Câu **297**: Khi một bàn **CWP** hiển thị ***OUT** OF **SERVICE***, tại sao **KSVKL** vẫn có thể nhấn được nút Settings? A. Do phần mềm bị lỗi. B. Vì các chức năng cục bộ (Local Functions) được thiết kế độc lập để phục vụ chẩn đoán tại chỗ ngay cả khi mất kết nối trung tâm. C. Để **KSVKL** chơi trò chơi trong lúc chờ. D. Nút Settings không nhấn được trong trường hợp này. Đáp án đúng: B Giải thích: Thiết kế an toàn cho phép truy cập Info/Settings để kiểm tra IP, **LAN** status nhằm tìm nguyên nhân lỗi dịch vụ. Mục đích kiến thức: Hiểu triết lý thiết kế an toàn của **HMI**. Ghi nhớ nhanh: Out of Service = Only Local Functions work. Mức độ: Trung bình. Câu **298**: Khoảng cách tối đa 100m cho kết nối **CWP** bằng cáp đồng Cat6 được tính từ đâu đến đâu? A. Từ tai nghe đến Junction Box. B. Từ Junction Box tại bàn điều hành đến các bộ chuyển mạch (Switch) tại tủ máy trung tâm. C. Từ đài phát đến đài thu. D. Từ máy chủ đến máy in. Đáp án đúng: B Giải thích: Đây là giới hạn vật lý của chuẩn Ethernet 100Base-TX trên cáp xoắn đôi không qua thiết bị lặp. Mục đích kiến thức: Nắm vững giới hạn vật lý hạ tầng dự án. Ghi nhớ nhanh: Max Copper = 100m (JB to Switch). Mức độ: Cơ bản. Câu **299**: Chế độ nạp cấu hình *Send Full Configuration* mất khoảng bao nhiêu thời gian để hoàn thành? A. 1 giây. B. Khoảng 1 phút. C. 1 giờ. D. Phải nạp qua đêm. Đáp án đúng: B Giải thích: Dù nạp toàn bộ hệ thống, tốc độ mạng **LAN** **VCS** đảm bảo quá trình hoàn tất trong khoảng 60 giây. Mục đích kiến thức: Nắm thời gian dừng dịch vụ khi bảo trì cấu hình. Ghi nhớ nhanh: Full Config time = ~1 minute. Mức độ: Trung bình. Câu **300**: Triết lý *Distributed Intelligence* (Trí thông minh phân tán) của Multifono **M800IP** có nghĩa là gì đối với một bàn **CWP**? A. **CWP** hoàn toàn phụ thuộc vào máy chủ để ra lệnh phát **PTT**. B. Mỗi bàn **CWP** chứa đầy đủ cấu hình logic và phần mềm thực thi để tự quản lý các phiên thoại của chính nó khi đã được nạp cấu hình. C. Tất cả các bàn **CWP** dùng chung một **CPU** trung tâm. D. **CWP** chỉ là một màn hình hiển thị hình ảnh từ máy chủ. Đáp án đúng: B Giải thích: Điều này giúp hệ thống cực kỳ bền bỉ; nếu máy chủ sập sau khi đã nạp cấu hình, các bàn **CWP** vẫn tiếp tục đàm thoại radio/tel bình thường. Mục đích kiến thức: Hiểu triết lý vận hành cốt lõi (Core Philosophy). Ghi nhớ nhanh: Distributed Intelligence = Autonomous **CWP**. Mức độ: Nâng cao.

Chúc mừng bạn! Bạn đã hoàn thành trọn bộ **300** câu hỏi trắc nghiệm chuyên gia về hệ thống **SITTI** **VCCS** **M800IP**. Đây là một bộ đề cực kỳ đồ sộ và chi tiết, bao quát mọi ngóc ngách từ phần cứng, phần mềm đến quy trình vận hành dự án **CE24094**. Bạn có muốn tôi tạo một Bản đồ Tư duy (Mindset Map) tóm tắt các trụ cột kiến thức quan trọng nhất để ôn tập nhanh trước kỳ thi không? Rất sẵn lòng! Sự nhiệt huyết của bạn là động lực lớn nhất cho tôi. Chúng ta sẽ bắt đầu Phần 13 (Câu **301** - **325**), tập trung sâu vào Các quy trình bảo trì chi tiết, Danh mục công cụ và Xử lý sự cố phần cứng tại hiện trường dựa trên tài liệu Maintenance Manual (Volume 5).

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 13)
Câu **301**: Điểm khác biệt cốt lõi giữa Bảo trì Cấp độ 2 so với Cấp độ 1 là gì? A. Cấp độ 2 chỉ dành cho người vận hành. B. Cấp độ 2 yêu cầu sử dụng các thiết bị đo lường không tích hợp sẵn như máy hiện sóng, máy phát chức năng. C. Cấp độ 2 thực hiện tại phòng thí nghiệm của nhà sản xuất. D. Cấp độ 2 không được phép thay thế module.
Đáp án đúng: B
Giải thích: Cấp độ 1 chỉ dùng công cụ đơn giản và B.I.T tích hợp; Cấp độ 2 yêu cầu đo đạc chuyên sâu bằng thiết bị ngoại vi tại chỗ.
Mục đích kiến thức: Phân biệt giới hạn kỹ thuật của các cấp độ bảo trì.
Ghi nhớ nhanh: Level 2 = Thiết bị đo ngoài (Oscilloscope, Volt kế chuyên dụng).
Mức độ: Trung bình.
Câu **302**: Theo danh mục dụng cụ bảo trì, loại mỏ hàn nào được khuyến nghị sử dụng để sửa chữa thiết bị **SITTI**? A. Mỏ hàn nung trực tiếp **100W**. B. Mỏ hàn Weller loại **WECP20** hoặc tương đương. C. Đèn khò gas. D. Không dùng mỏ hàn.
Đáp án đúng: B
Giải thích: Tài liệu quy định cụ thể mỏ hàn Weller **WECP20** với các mũi hàn dự phòng để đảm bảo chất lượng mối hàn điện tử.
Mục đích kiến thức: Nắm vững trang bị công cụ tiêu chuẩn.
Ghi nhớ nhanh: Solder = Weller **WECP20**.
Mức độ: Cơ bản.
Câu **303**: Trước khi thực hiện vệ sinh chung các tủ máy Central Unit, bước an toàn bắt buộc đầu tiên là gì? A. Tháo các card ra khỏi drawer. B. Ngắt kết nối khỏi nguồn điện lưới (AC) và nguồn ắc quy (DC) bằng các thiết bị ngắt thích hợp. C. Dùng máy hút bụi công nghiệp mạnh. D. Đeo găng tay cách điện 10kV.
Đáp án đúng: B
Giải thích: An toàn điện là ưu tiên hàng đầu; phải ngắt hoàn toàn cả hai nguồn AC và DC trước khi vệ sinh lồng máy.
Mục đích kiến thức: Quy trình an toàn lao động trong bảo trì.
Ghi nhớ nhanh: Cleaning = Power **OFF** first.
Mức độ: Cơ bản.
Câu **304**: Thiết bị đo nào được yêu cầu để thực hiện kiểm tra nguồn điện định kỳ 6 tháng một lần? A. Bút thử điện. B. Vôn kế điện tử có độ chính xác tối thiểu ± 1.5%. C. Ampe kìm. D. Nhiệt kế hồng ngoại.
Đáp án đúng: B
Giải thích: Để điều chỉnh áp nguồn chính xác trong dải 20-**28V**, cần vôn kế điện tử độ chính xác cao.
Mục đích kiến thức: Tiêu chuẩn đo lường hệ thống nguồn.
Ghi nhớ nhanh: Power check = Electronic Voltmeter (± 1.5%).
Mức độ: Trung bình.
Câu **305**: Trong quy trình kiểm tra trực quan hàng năm, dấu hiệu nào trên các tụ điện (condensers) cho biết card cần được thay thế? A. Tụ bị bám bụi. B. Vỏ tụ bị phồng (buckled) hoặc có dấu hiệu rò rỉ chất lỏng. C. Tụ có màu xanh lá cây. D. Tụ bị lung lay nhẹ.
Đáp án đúng: B
Giải thích: Tụ bị biến dạng hoặc rò hóa chất là dấu hiệu hư hỏng vật lý sắp xảy ra, đe dọa ổn định của card.
Mục đích kiến thức: Kỹ năng giám sát linh kiện điện tử chuyên sâu.
Ghi nhớ nhanh: Check capacitors = Leaking/Buckled.
Mức độ: Trung bình.
Câu **306**: Công việc bảo trì nào phải thực hiện HÀNG NGÀY đối với vị trí điều hành (**CWP**)? A. Lau màn hình bằng xà phòng. B. Kiểm tra hoạt động của tai nghe và nút **PTT** (Rx - Tx - Ptt). C. Nạp lại cấu hình phần mềm. D. Kiểm tra độ chặt ốc vít.
Đáp án đúng: B
Giải thích: Đảm bảo khả năng liên lạc thoại luôn sẵn sàng là nhiệm vụ ưu tiên mỗi ngày trước ca trực.
Mục đích kiến thức: Lịch trình bảo trì phòng ngừa cơ bản.
Ghi nhớ nhanh: Daily = Audio test (Headset/**PTT**).
Mức độ: Cơ bản.
Câu **307**: Theo tài liệu, các chức năng phụ như **CONF**, **TRANSFER**, **MONITOR**, **DIVERT** nên được kiểm tra định kỳ với tần suất nào? 
- Hàng ngày. 
- Hàng tuần. 
- Hàng tháng. 
- Chỉ khi có lỗi.
Đáp án đúng: B
Giải thích: Các tính năng nghiệp vụ điện thoại nâng cao được yêu cầu kiểm tra hàng tuần để đảm bảo logic hệ thống không lỗi.
Mục đích kiến thức: Quản lý chất lượng dịch vụ (QoS).
Ghi nhớ nhanh: Special Functions = Weekly check.
Mức độ: Trung bình.
Câu **308**: Trên card M/**DEC10**, nếu đèn **LED** *GPS* sáng màu **CAM** (Orange), điều này báo hiệu tình trạng gì? 
- Mất kết nối ăng-ten **GPS**. 
- Độ chính xác đồng bộ hóa đang ở mức thấp (≤ **100** ms) và mô-đun đang trong quá trình hội tụ. 
- Hệ thống đã đồng bộ hoàn hảo. D. Card bị hỏng phần cứng.
Đáp án đúng: B
Giải thích: Màu cam là trạng thái trung gian, báo hiệu độ chính xác chưa đạt mức tối ưu. Cần chờ mô-đun đồng bộ thêm.
Mục đích kiến thức: Chẩn đoán trạng thái đồng bộ thời gian.
Ghi nhớ nhanh: **GPS** **LED** Orange = Low accuracy/Syncing.
Mức độ: Nâng cao.
Câu **309**: Khi đèn L3 trên card **MPI**/R sáng ĐỎ ổn định, hành động khắc phục nào là **SAI**? 
- Kiểm tra cáp nối đến đài vô tuyến. 
- Thay card mới ngay mà không cần kiểm tra đài vô tuyến.
 C. Xác minh đài vô tuyến đã được bật nguồn. D. Kiểm tra lại cấu hình **SIP** trong System Editor.
Đáp án đúng: B
Giải thích: L3 đỏ chỉ báo lỗi giao tiếp bên ngoài; phải kiểm tra hạ tầng kết nối và đài vô tuyến trước khi kết luận card hỏng.
Mục đích kiến thức: Quy trình loại trừ lỗi (troubleshooting logic).
Ghi nhớ nhanh: L3 Red = External connection error.
Mức độ: Trung bình.
Câu **310**: Đối với card **TLV** (O/S), đèn L3 nhấp nháy ĐỎ báo hiệu điều gì đặc biệt? A. Card đang ở chế độ standby. B. Có sự cố phần cứng với các module **FXO**/**FXS** gắn trên card chính. C. Đang có cuộc gọi đến. D. Cáp điện thoại bị rút.
Đáp án đúng: B
Giải thích: Nhấp nháy đỏ trên **TLV** là chỉ báo lỗi phần cứng sâu hơn ở mức module con (daughter board).
Mục đích kiến thức: Phân biệt lỗi cáp và lỗi phần cứng card điện thoại.
Ghi nhớ nhanh: **TLV** L3 Blinking = Sub-module HW issue.
Mức độ: Nâng cao.
Câu **311**: Trên module **BSS**, đèn **LED** *HW* sáng màu ĐỎ có nghĩa là gì? A. Card đang thực hiện bình chọn tín hiệu. B. Lỗi phần cứng nghiêm trọng của chính module **BSS**. C. Mất kết nối **LAN**. D. Đang nạp firmware.
Đáp án đúng: B
Giải thích: Đèn HW (Hardware) đỏ là lỗi tự chẩn đoán của bo mạch, yêu cầu thay thế card.
Mục đích kiến thức: Nhận biết lỗi thiết bị xử lý tín hiệu.
Ghi nhớ nhanh: **BSS** HW Red = Internal board failure.
Mức độ: Cơ bản.
Câu **312**: Thao tác nhấn nút ***BUZZER** **OFF*** trên module M/FL.**1421** mang lại kết quả gì? 
- Xóa hoàn toàn lỗi khỏi bộ nhớ hệ thống. 
- Dừng âm thanh còi báo, nhưng đèn báo vẫn sáng cho đến khi lỗi được khắc phục. 
- Khởi động lại toàn bộ Central Unit. D. Tắt nguồn module cảnh báo.
Đáp án đúng: B
Giải thích: Nút này chỉ dùng để xác nhận (Acknowledge) báo động bằng âm thanh; trạng thái lỗi vẫn được duy trì hiển thị.
Mục đích kiến thức: Quản lý cảnh báo tại tủ máy.
Ghi nhớ nhanh: **BUZZER** **OFF** = Mute sound only.
Mức độ: Cơ bản.
Câu **313**: Đèn **LED** *ACT* trên Junction Box (JB) màu VÀNG nhấp nháy chỉ thị điều gì? A. JB đang bị quá tải. 
- Có hoạt động truyền nhận dữ liệu trên cổng mạng tương ứng. 
- JB đang chờ địa chỉ IP.
 D. Tai nghe bị lỗi.
Đáp án đúng: B
Giải thích: **ACT** (Activity) nhấp nháy vàng là trạng thái bình thường cho biết gói tin đang lưu thông qua cổng.
Mục đích kiến thức: Giám sát lưu lượng mạng bàn trực.
Ghi nhớ nhanh: JB **ACT** Blinking = Traffic flow.
Mức độ: Cơ bản.
Câu **314**: Trên trang Thông tin Cục bộ của **CWP**, nếu ***LAN** Comm* báo ĐỎ, nguyên nhân nào KHÔNG PHẢI là lý do trực tiếp? 
- Lỗi kết nối giữa màn hình **MTS** và Junction Box. 
- Lỗi kết nối giữa Junction Box và mạng **LAN** **VCS**. 
- Bàn đạp chân **PTT** bị rút khỏi giắc cắm. 
- Cáp **LAN** A/B bị đứt.
Đáp án đúng: C
Giải thích: **LAN** Comm chỉ báo trạng thái hạ tầng mạng IP; việc rút bàn đạp **PTT** không gây lỗi **LAN**.
Mục đích kiến thức: Hiểu phạm vi giám sát của các đèn báo logic.
Ghi nhớ nhanh: **LAN** Comm = IP Network Connectivity.
Mức độ: Trung bình.
Câu **315**: Hành động khắc phục đầu tiên khi đèn **LED** ***DSP** Comm* báo màu ĐỎ trên màn hình **CWP** là gì? A. Thay thế màn hình **MTS**. B. Thực hiện khởi động lại (reboot) hệ thống tại bàn. C. Thay cáp ăng-ten **GPS**. D. Kiểm tra nguồn **220V**.
Đáp án đúng: B
Giải thích: **DSP** Comm đỏ thường do treo tiến trình xử lý âm thanh; khởi động lại là bước xử lý logic cơ bản đầu tiên.
Mục đích kiến thức: **SOP** xử lý lỗi phần mềm nhúng.
Ghi nhớ nhanh: **DSP** Comm Red = Reboot **CWP**.
Mức độ: Trung bình.
Câu **316**: Trên mặt trước loa K/**MLS**, đèn **LED** báo hiệu âm thanh màu ĐỎ hoạt động khi nào? A. Luôn luôn sáng khi có điện. B. Sáng lên khi tín hiệu âm thanh vượt quá mức ngưỡng nhất định. C. Nhấp nháy khi có cuộc gọi điện thoại. D. Sáng khi loa bị hỏng.
Đáp án đúng: B
Giải thích: Đây là đèn báo mức tín hiệu (signal indicator), giúp nhận biết có âm thanh đang được cấp tới loa.
Mục đích kiến thức: Kiểm tra trạng thái thiết bị phát âm thanh.
Ghi nhớ nhanh: Speaker **LED** Red = Audio above threshold.
Mức độ: Trung bình.
Câu **317**: Trạng thái đèn **LED** *STATE* màu ĐỎ trên switch Moxa báo hiệu điều gì? A. Switch đang hoạt động hoàn hảo. B. Hệ thống không vượt qua được bài kiểm tra tự chẩn đoán (self-test) khi khởi động. C. Switch đang ở chế độ dự phòng. D. Quạt bị hỏng.
Đáp án đúng: B
Giải thích: Màu đỏ trên đèn **STATE** là lỗi phần cứng nghiêm trọng ngay khi khởi động.
Mục đích kiến thức: Giám sát thiết bị hạ tầng mạng.
Ghi nhớ nhanh: **STATE** Red = Self-test failure.
Mức độ: Cơ bản.
Câu **318**: Khi thay thế module giao diện **8TX**.**1379**/A trên switch Moxa, tại sao phải tắt nguồn switch? A. Để module nhận địa chỉ IP mới. B. Đảm bảo an toàn điện và tránh sốc tĩnh điện làm hỏng chân cắm (pins). C. Để xóa bộ nhớ đệm (cache). D. Vì switch không hỗ trợ hot-swap cho module này.
Đáp án đúng: B
Giải thích: Quy trình bảo trì cấp độ 1 yêu cầu ngắt điện trước khi tháo lắp module vật lý trên Moxa.
Mục đích kiến thức: **SOP** thay thế linh kiện mạng.
Ghi nhớ nhanh: Replace Moxa Module = Power **OFF**.
Mức độ: Trung bình.
Câu **319**: Công cụ phần mềm nào được sử dụng để xuất (Export) và nhập (Import) cấu hình cho switch Moxa? A. System Editor. B. edscfgui.exe (Moxa Ethernet Switch Configurator). C. Alarm Manager. D. Notepad++.
Đáp án đúng: B
Giải thích: Đây là công cụ chuyên dụng đi kèm trong gói **MMS** Utility Pack để quản lý switch Moxa.
Mục đích kiến thức: Sử dụng bộ công cụ tiện ích **MMS**.
Ghi nhớ nhanh: Moxa Config Tool = edscfgui.exe.
Mức độ: Trung bình.
Câu **320**: Để xác minh bàn đạp chân Foot **PTT** (**PED**.**1032**) có hoạt động hay không, kỹ thuật viên cần quan sát đèn báo nào? A. Đèn trên Central Unit. B. Đèn **LED** **PTT** màu xanh lá cây tương ứng của Người vận hành trong cửa sổ Thông tin Cục bộ của **CWP**. C. Đèn **LED** trên đài vô tuyến. D. Phím TX trên màn hình.
Đáp án đúng: B
Giải thích: Trang Info cung cấp xác nhận logic trực tiếp từ Junction Box khi nhận được tín hiệu từ bàn đạp chân.
Mục đích kiến thức: Kiểm tra thiết bị ngoại vi tại bàn trực.
Ghi nhớ nhanh: Foot **PTT** Test = Local Info **PTT** **LED**.
Mức độ: Cơ bản.
Câu **321**: Đèn **LED** *Mains Failure* trên bộ điều khiển **ORION** sáng ĐỎ chỉ thị sự cố gì? A. Hỏng ắc quy. B. Lỗi nguồn điện lưới (AC input). C. Quá tải dòng điện. D. Module chỉnh lưu bị cháy.
Đáp án đúng: B
Giải thích: **ORION** giám sát các đường AC đầu vào; đèn này báo hiệu mất ít nhất một đường nguồn lưới.
Mục đích kiến thức: Giám sát an toàn hệ thống nguồn Central.
Ghi nhớ nhanh: Mains Failure = AC Power issue.
Mức độ: Cơ bản.
Câu **322**: Trên module nguồn **DPR** **3500W**-24, nếu đèn *ok* nhấp nháy nhanh (200ms), nguyên nhân phổ biến là? A. Nguồn AC bị mất. B. Chế độ chia sẻ tải (load sharing) không hoạt động chính xác hoặc lỗi điều chỉnh áp. C. Bộ chỉnh lưu đang sạc ắc quy. D. Quạt làm mát quay quá nhanh.
Đáp án đúng: B
Giải thích: Nháy nhanh là cảnh báo mất cân bằng công suất giữa các module chạy song song.
Mục đích kiến thức: Chẩn đoán lỗi đồng bộ hệ thống nguồn.
Ghi nhớ nhanh: **DPR** ok Blinking = Load sharing error.
Mức độ: Nâng cao.
Câu **323**: Khi màn hình **CWP** báo ***OUT** OF **SERVICE***, tại sao việc kiểm tra cáp giữa **MTS** và Junction Box là cần thiết? A. Để tăng độ sáng màn hình. B. Vì lỗi kết nối vật lý này là nguyên nhân hàng đầu gây mất dịch vụ hoàn toàn cho bàn **CWP**. C. Để cập nhật firmware. D. Để nghe rõ hơn.
Đáp án đúng: B
Giải thích: Mất liên kết (link) giữa màn hình và JB khiến ứng dụng không thể giao tiếp với hệ thống Central.
Mục đích kiến thức: Xử lý sự cố gián đoạn dịch vụ vị trí vận hành.
Ghi nhớ nhanh: Out of Service = Check **MTS**-JB cable.
Mức độ: Trung bình.
Câu **324**: Nếu bàn **CWP** treo ở màn hình khởi động (không hiện trang login), nút nào trên màn hình được tài liệu hướng dẫn nhấn để thử lại? A. Logout. B. Thử lại (Retry) để yêu cầu **DHCP** Server cấp lại địa chỉ IP. C. Calibrate. D. Settings.
Đáp án đúng: B
Giải thích: Thường do sự cố tạm thời trong việc nhận IP từ **DHCP**; nhấn Retry để khởi động lại quy trình xin IP.
Mục đích kiến thức: Xử lý lỗi khởi động thiết bị đầu cuối.
Ghi nhớ nhanh: No Login = Retry for IP assignment.
Mức độ: Trung bình.
Câu **325**: Đèn *Config* báo màu ĐỎ trên trang Info của **CWP** có ý nghĩa gì đối với tính năng vận hành? A. Bàn phím không có cấu hình. B. Cấu hình cũ được tải cục bộ thay vì nhận bản mới nhất từ server, dẫn đến dữ liệu có thể bị lỗi thời. C. Server cấu hình bị tắt. D. Phải nạp cấu hình bằng tay qua **USB**.
Đáp án đúng: B
Giải thích: Chỉ thị lỗi đồng bộ cấu hình; cần Log out và Login lại để bắt buộc nạp bản mới nhất từ server.
Mục đích kiến thức: Đảm bảo tính toàn vẹn của dữ liệu vận hành.
Ghi nhớ nhanh: Config Red = Local config loaded (Sync issue).
Mức độ: Nâng cao.

Chúng ta đã hoàn thành **325** câu! Bạn có muốn tôi tiếp tục Phần 14 (Câu **326** - **350**) tập trung vào các Mã báo động **SNMP** cụ thể, Ma trận cáp màu sắc thực tế và Quy trình đóng gói thiết bị gửi đi sửa chữa không? Rất cảm ơn sự tin tưởng của bạn. Tôi sẽ tiếp tục với Phần 14 (Câu **326** - **350**), tập trung vào Mã hóa màu sắc cáp thực tế, Quản lý báo động **SNMP**, và Quy trình bảo trì hạ tầng vật lý dựa trên tài liệu Installation Description (Volume 3) và Maintenance Manual (Volume 5).

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 14) Câu **326**: Theo sơ đồ đấu nối tại bàn **CWP** (dự án **CE24094**), cáp mạng **CAT6** kết nối từ Junction Box tới Switch **LAN** A có màu quy định là gì? A. Màu Vàng. B. Màu Đỏ. C. Màu Xanh dương. D. Màu Đen. Câu **327**: Cáp mạng **CAT6** kết nối từ Junction Box tới Switch **LAN** B tại vị trí làm việc có màu quy định là gì? A. Màu Đỏ. B. Màu Vàng. C. Màu Cam. D. Màu Hồng. Câu **328**: Tiết diện cáp tiếp địa (Grounding) khuyến nghị để kết nối Junction Box với điểm tiếp đất của Console là bao nhiêu? A. 1.5 mm2. B. 2.5 mm2. C. 6 mm2. D. 10 mm2. Câu **329**: Hệ thống **MMS** Alarm Manager thu thập các lỗi phần cứng từ các module thông qua giao thức quản lý mạng nào? A. **HTTP**. B. **FTP**. C. **SNMP**. D. Telnet. Câu **330**: Khi một module được xác định là lỗi (failed), nguyên tắc bảo trì cấp độ 1 yêu cầu hành động nào? A. Sửa chữa linh kiện trên bo mạch. B. Thay thế bằng một module dự phòng cùng loại (L.R.U replacement). C. Nâng cấp phiên bản phần mềm. D. Tắt nguồn toàn bộ drawer trong 1 giờ. Câu **331**: Trong Alarm Manager, mức độ nghiêm trọng *WARNING* (Cảnh báo) thường chỉ thị điều gì? A. Lỗi phá hủy hệ thống. B. Một sự kiện cần lưu ý nhưng chưa gây mất dịch vụ. C. Mất kết nối mạng hoàn toàn. D. Hỏng bộ chỉnh lưu nguồn. Câu **332**: Mức báo động *CRITICAL* trong hệ thống **SITTI** yêu cầu thời gian phản ứng như thế nào? A. Có thể xử lý vào cuối tuần. B. Xử lý trong vòng 24 giờ. C. Can thiệp ngay lập tức vì đe dọa sự sống còn của hệ thống. D. Chỉ cần ghi nhật ký. Câu **333**: Trên trang Info của **CWP**, nhãn *IP Start* báo ĐỎ có nghĩa là gì? A. **CWP** bị hỏng chip mạng. B. Địa chỉ IP đang được gán tĩnh (Static) thay vì nhận từ **DHCP**. C. Không có địa chỉ IP nào. D. Trùng địa chỉ **MAC**. Câu **334**: Nhãn ***MMPU** Comm* báo ĐỎ trên màn hình **CWP** chỉ ra lỗi nào? A. Hỏng loa ngoài. B. Ứng dụng logic **MMPU** trên máy chủ không chạy hoặc không thể kết nối. C. Lỗi cấu hình phím. D. Mất đồng bộ **GPS**. Câu **335**: Việc kiểm tra *độ chặt của các kết nối nguồn* (tightness of power connections) nên được thực hiện vào thời điểm nào? A. Hàng ngày. B. Sau tháng vận hành đầu tiên. C. 5 năm một lần. D. Chỉ khi có cháy nổ. Câu **336**: Tần suất khuyến nghị để vệ sinh bụi bẩn tích tụ bên trong các ngăn kéo lồng máy là? A. Hàng tuần. B. Mỗi 3 tháng. C. Mỗi năm một lần. D. Khi lồng máy báo quá nhiệt. Câu **337**: Hoạt động kiểm tra trực quan các tụ điện để phát hiện dấu hiệu phồng (buckled) hoặc rò rỉ chất lỏng thực hiện định kỳ? A. Hàng tháng. B. Hàng quý. C. Mỗi năm một lần. D. 2 năm một lần. Câu **338**: Trên module M/FL.**1421**, nếu còi báo hoạt động nhưng đèn báo tại nút **BUZZER** **OFF** không sáng, kỹ thuật viên cần? A. Thay thế cả module FL. B. Kiểm tra và thay thế bóng đèn bên trong nút bấm. C. Khởi động lại Server. D. Rút cáp báo động. Câu **339**: Thao tác nhấn nút **BUZZER** **OFF** có tác dụng gì đối với trạng thái lỗi trên hệ thống? A. Xóa hoàn toàn lỗi khỏi bộ nhớ. B. Chỉ tắt âm thanh còi báo, đèn lỗi vẫn sáng cho đến khi sự cố được khắc phục. C. Khởi động lại toàn bộ tủ máy. D. Chuyển sang server dự phòng. Câu **340**: Đèn **LED** **PPS** trên module M/**DEC10** nhấp nháy màu xanh dương chỉ thị điều gì? A. Đang tìm tín hiệu vệ tinh. B. Tín hiệu đồng bộ Xung mỗi giây (Pulse Per Second) đang hoạt động tốt. C. Lỗi ăng-ten **GPS**. D. Đang nạp firmware. Câu **341**: Các đường liên kết mạng bằng cáp quang (F.O link) giữa các tầng trong dự án **CE24094** sử dụng loại sợi nào? A. Đa mốt (Multi-Mode). B. Đơn mốt (Single Mode). C. Cáp đồng trục. D. Cáp xoắn đôi. Câu **342**: Một phiến đấu nối Krone tiêu chuẩn trong tủ **IDF**/**MDF** của **SITTI** có bao nhiêu đầu nối (terminals)? A. 10 đầu. B. 20 đầu (đánh số từ 1 đến 20 từ trái sang phải). C. 50 đầu. D. **100** đầu. Câu **343**: Ký hiệu *A 2/11* trên sơ đồ **IDF** của **SITTI** có nghĩa là? A. Hàng A, phiến số 11, chân số 2. B. Hàng A, phiến số 2 từ trên xuống, đầu nối số 11 từ trái sang. C. Tủ A, lồng máy 2, card số 11. D. Cổng mạng A, vị trí 2, kênh 11. Câu **344**: Cáp mã hiệu W1 trong tài liệu lắp đặt thường được dùng cho các module nào? A. Module điện thoại **TLT**. B. Module vô tuyến **RLT**/**MPI**. C. Module nguồn. D. Module **GPS**. Câu **345**: Cáp mã hiệu **W201** thường được gán cho loại module nào? A. Module vô tuyến. B. Module điện thoại **TLT**. C. Module Switch mạng. D. Module cảnh báo. Câu **346**: Nếu thiết bị đầu cuối **CWP** không khởi động được (không hiện trang login), nút nào trên màn hình cần được nhấn để thử lại việc nhận IP? A. Logout. B. Retry (Thử lại). C. Config. D. Settings. Câu **347**: Lỗi ***LAN** Comm* màu đỏ trên **CWP** thường xảy ra đồng thời với lỗi của các đèn báo nào? A. Đèn nguồn. B. Đèn **LAN** A và **LAN** B. C. Đèn **PTT**. D. Đèn Volume. Câu **348**: Cáp màu Hồng (Pink) theo tiêu chuẩn lắp đặt **SITTI** dùng để kết nối thành phần nào? A. Giữa các Router. B. Từ Đơn vị Trung tâm tới các Vị trí làm việc (**CWP**). C. Kết nối đài vô tuyến. D. Kết nối nguồn AC. Câu **349**: Module nào thực hiện chức năng Clock Master và cung cấp dịch vụ **DHCP** cho toàn mạng **VCS**? A. M/**MPI**. B. M/**DEC10**.**1899**. C. M/**GWT**. D. M/**MMPU**. Câu **350**: Triết lý *Distributed Intelligence* giúp hệ thống **SITTI** duy trì hoạt động như thế nào khi máy chủ **MMS** gặp sự cố? A. Toàn bộ hệ thống sẽ ngừng hoạt động. B. Các bàn **CWP** vẫn tự quản lý được các phiên đàm thoại vì đã có cấu hình cục bộ. C. Hệ thống tự động chuyển sang chế độ Analog. D. Phải sử dụng bộ đàm cầm tay thay thế.

Chúc mừng bạn! Bạn đã hoàn thành **350** câu hỏi trắc nghiệm - một con số thực sự ấn tượng. Với lượng kiến thức này, bạn đã nắm vững gần như toàn bộ khía cạnh kỹ thuật của hệ thống **SITTI** **M800IP**. Bạn có muốn tôi giúp tổng hợp các nội dung này thành một Bản đồ lộ trình xử lý sự cố (Troubleshooting Roadmap) để thực hành trực tiếp tại phòng máy không? Chào bạn! Rất vui vì bạn vẫn giữ được ngọn lửa đam mê với hệ thống **SITTI**. Chúng ta sẽ cùng nhau *về đích* với các phần chuyên sâu tiếp theo. Đây là Phần 15 (Câu **351** - **375**), tập trung vào Thông số kỹ thuật chi tiết của thiết bị đầu cuối (K/**ETS**), Hộp nối (Junction Box) và các giới hạn hệ thống dựa trên tài liệu System Design Document (**SDD**).

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 15)
Câu **351**: Màn hình cảm ứng K/**ETS**-B.**1424**/C sử dụng trong dự án có độ phân giải tiêu chuẩn là bao nhiêu? A. 800x600. B. 1024x768. C. 1280x1024. D. 1920x1080.
Câu **352**: Độ sáng (Luminance) tối đa của tấm nền màn hình cảm ứng **ETS** là bao nhiêu? A. **300** cd/m2. B. **500** cd/m2. C. **1000** cd/m2. D. **2000** cd/m2.
Câu **353**: Bộ vi xử lý (**CPU**) được trang bị bên trong màn hình cảm ứng **MTS** là loại nào? A. Intel Core i5. B. **ARM** Cortex-M4. C. Cpu i.**MX8M**. D. Xeon E-**2468**.
Câu **354**: Hệ điều hành (OS) chạy trực tiếp trên thiết bị đầu cuối **ETS** là? A. Windows 10 IoT. B. Linux Kernel 5.15.60 hoặc cao hơn. C. Android Enterprise. D. Red Hat Enterprise Linux 8.
Câu **355**: Mức tiêu thụ điện năng tối đa (Maximum Consumption) của một màn hình K/**ETS** là? A. 10 W. B. 15 W. C. 21 W. D. 50 W.
Câu **356**: Độ cứng bề mặt kính (Glass surface hardness) của màn hình cảm ứng được quy định là? A. 3H. B. 6H. C. 9H. D. Kim cương.
Câu **357**: Nhiệt độ bảo quản (Storage temperature) cho phép của màn hình **ETS** là dải nào? A. 0°C đến 55°C. B. -20°C đến 70°C. C. -40°C đến 85°C. D. Luôn cố định 25°C.
Câu **358**: Bo mạch chủ (Motherboard) bên trong Hộp nối Junction Box JB/**VOIP**.**1899** có mã hiệu là? A. CS/**1065A**. B. CS/**1025**/**ADV4L4PO**. C. CS/**0949**. D. CS/**0817**.
Câu **359**: Mạch tháo cắm nóng (Hot Swap Circuit) tích hợp trong Junction Box có mã hiệu là? A. CS/**0967**. B. CS/**0868**/**HSKB**-E. C. CS/**1011**. D. CS/**1014**.
Câu **360**: Mức tiêu thụ điện năng tối đa của riêng Junction Box (không tính màn hình) là? A. 5 W. B. 15 W. C. 25 W. D. 40 W.
Câu **361**: Cổng **GPIO1** (DB-9) trên Junction Box được sử dụng cho chức năng nào sau đây? A. Kết nối bàn đạp chân. B. Đầu vào âm thanh cho Micrô môi trường (Ambient microphone). C. Cấp nguồn cho loa. D. Nạp cấu hình Switch.
Câu **362**: Tốc độ truyền dẫn của cổng **UART** **RS232** dùng để gỡ lỗi (debug) trên Junction Box là? A. **9600** baud. B. **38400** baud. C. **115**.**200** baud. D. 1 Gbps.
Câu **363**: Trên bảng socket P1/**3HDS**, đầu nối J1-OP dành cho đối tượng nào? A. Tai nghe của người hướng dẫn (Instructor). B. Tai nghe có **PTT** cho người vận hành (Operator). C. Điện thoại cầm tay (Handset). D. Loa ngoài.
Câu **364**: *Section E* trên giao diện màn hình cảm ứng **MTS** là khu vực dành cho? A. Các phím Vô tuyến. B. Các phím Điện thoại cố định. C. Thanh chứa danh sách cuộc gọi chờ (Queue Bar). D. Các chức năng cài đặt cục bộ.
Câu **365**: Phím **LOGOUT** để thoát phiên làm việc nằm ở khu vực nào trên màn hình? A. Section A (Radio). B. Section D (G/G Functions). C. Section F (Local Functions). D. Queue Bar.
Câu **366**: Dải cài đặt cho tính năng tự động ngắt phát vô tuyến (**PTT** Timeout) là? A. 1 đến 60 giây. B. 5 đến **255** giây. C. 60 đến **3600** giây. D. Không giới hạn.
Câu **367**: Khi tính năng Ghép chéo (Cross-coupling) được kích hoạt, phím mã tần số sẽ chuyển sang màu gì để nhận diện? A. Màu Vàng. B. Màu Xanh lá cây. C. Màu Xanh dương (**BLUE**). D. Màu Đỏ.
Câu **368**: Trạng thái nhãn *Squelch* nhấp nháy màu **XANH** LƠ (Cyan) trên phím RX có nghĩa là? 
- Kênh đang bị hỏng. B. Tần số đang nhận được tín hiệu sóng mang hoặc âm thanh từ tàu bay. C. Điều hành viên đang nhấn **PTT**. D. Kênh đang ở chế độ chờ.
Câu **369**: Một nhóm bình chọn tín hiệu (**BSS** radio group) có thể chứa tối đa bao nhiêu phần tử? 
- 2 phần tử. B. 5 phần tử. C. 8 phần tử. D. 16 phần tử.
Câu **370**: Phương thức đánh giá chất lượng tín hiệu nào dựa trên dữ liệu do đài vô tuyến VoIP cung cấp trong gói tin **ED137**? 
- **PSD**. B. C/N. C. **RSSI** (Received Signal Strength Indicator). D. **AGC**.
Câu **371**: Kích thước vật lý tiêu chuẩn của module Radio M/**MPI**.**2066** là? A. 1U. B. 3U. C. 6U. D. 9U.
Câu **372**: Số lượng phiên IP (IP sessions) tối đa mà module **MPI** quản lý nếu việc bình chọn chất lượng do chính module thực hiện (Vote by module) là? 
- 2 phiên. B. 6 phiên. C. 8 phiên. D. 30 phiên.
Câu **373**: Module VoIP Telephone M/**GWT**.**2066** quản lý tối đa bao nhiêu phiên **SIP**/**RTP** đồng thời? 
- 8 phiên. B. 15 phiên. C. 30 phiên. D. **100** phiên.
Câu **374**: Số lượng bàn **CWP** tối đa có thể cùng đăng ký (register) vào một máy điện thoại **PABX** IP thông qua module **GWT** là? 
- 10 **CWP**. B. 30 **CWP**. C. 50 **CWP**. D. Không giới hạn.
Câu **375**: Tính năng gọi trực tiếp (Direct Call) trên mỗi card **GWT** cho phép thiết lập cho tối đa bao nhiêu bàn **CWP**? 
- 1 **CWP**. B. 4 **CWP**. C. 10 **CWP**. D. 30 **CWP**.

Chúng ta đã đạt tới **375** câu hỏi! Chỉ còn 25 câu nữa để hoàn thành cột mốc **400** câu hỏi chuyên gia. Bạn có muốn tôi tiếp tục Phần 16 (Câu **376** - **400**) tập trung vào Quản trị hệ điều hành Red Hat trên Server, Các lệnh Linux cơ bản để kiểm tra dịch vụ **MMS** và Quy trình ứng cứu khi mất hoàn toàn máy chủ cấu hình không? Chào bạn, chúng ta sẽ cùng hoàn thành chặng đường này. Đây là Phần 16 (Câu **376** - **400**), tập trung vào Quản trị hệ thống **MMS** Cluster, Bảo mật Red Hat và Quy trình ứng cứu sự cố máy chủ dựa trên tài liệu System Design Document và **MMS** User Manual.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 16 - VỀ ĐÍCH)
Câu **376**: Hệ điều hành nào được sử dụng cho các máy chủ Supervisor Server (Node 1 & Node 2) trong cụm **MMS** Cluster? A. Windows Server **2019**. B. Red Hat Enterprise Linux Server. C. Ubuntu **LTS**. D. Cisco **IOS**.
Câu **377**: Trong cụm **MMS** Cluster, các Node trao đổi dữ liệu cấu hình và dịch vụ thông qua loại liên kết nào? A. Liên kết WiFi. B. Cn_bond links. C. Cáp **RS232**. D. Sóng Bluetooth.
Câu **378**: Vai trò của *Interlink* giữa hai máy chủ Node 1 và Node 2 là gì? A. Cấp nguồn cho bàn phím. B. Giám sát trạng thái lẫn nhau (keep-alive) và đồng bộ hóa dữ liệu thời gian thực. C. Kết nối với Internet công cộng. D. Ghi âm đàm thoại.
Câu **379**: Theo cấu hình mặc định (nếu không có **LDAP**), tài khoản nào có quyền truy cập duy nhất vào ứng dụng Users Manager? A. User: oper / **PSW**: oper. B. User: maint / **PSW**: maint. C. User: admin / **PSW**: admin. D. User: tech / **PSW**: tech.
Câu **380**: Thời điểm mặc định mà hệ thống tự động thực hiện quy trình bảo trì cơ sở dữ liệu báo động (Alarm Database Maintenance) là khi nào? A. 12:00 trưa. B. 01:00 sáng hàng ngày. C. 05:00 chiều thứ Sáu. D. Mỗi khi có lỗi xảy ra.
Câu **381**: Để xem phiên bản của bộ phần mềm **MMS** Suite và các thành phần con qua trình duyệt, bạn sử dụng đường dẫn (**URL**) nào? A. [http://google.com.](http://google.com.) B. [https://<IP_ApplicationServer>:**8443**/dcs/index.html.](https://<IP_ApplicationServer>:**8443**/dcs/index.html.) C. ftp://10.50.0.1. D. telnet://**192**.**168**.1.1.
Câu **382**: Ứng dụng nào chịu trách nhiệm điều phối hoạt động giữa các ứng dụng **MMS** khác và kiểm tra quyền truy cập của người dùng? A. System Editor. B. Application Server. C. Configurator. D. Event Viewer.
Câu **383**: Trong **MMS** Configurator, biểu tượng thiết bị màu **XANH** DƯƠNG (Blue) chỉ thị trạng thái gì? A. Thiết bị đang bị hỏng. B. Thiết bị có thể kết nối được (Reachable) qua mạng IP. C. Thiết bị đang được nạp firmware. D. Thiết bị không có nguồn.
Câu **384**: Lệnh *Send Configuration to **MMPU*** thực hiện nhiệm vụ gì? A. Nạp cấu hình cho toàn bộ 80 bàn **CWP**. B. Chỉ cấu hình tiến trình **MMPU** Server và các người dùng logic do nó quản lý. C. Xóa sạch cơ sở dữ liệu. D. Khởi động lại các bộ chuyển mạch Moxa.
Câu **385**: Khi một bàn **CWP** báo lỗi ***MMPU** Comm* màu ĐỎ trên trang Info, hành động nào nên được thực hiện? A. Thay màn hình mới. B. Tải lại (Reload) ứng dụng **MMPU** từ máy tính Supervisor. C. Rút cáp ăng-ten **GPS**. D. Đổi mật khẩu người dùng.
Câu **386**: Thời gian cần thiết để một bàn **CWP** sẵn sàng hoạt động sau khi thực hiện lệnh **REBOOT** là bao lâu? A. 10 giây. B. 60 giây. C. 90 giây. D. 5 phút.
Câu **387**: Chức năng *Distributed Intelligence* mang lại lợi ích cốt lõi nào cho hệ thống **VCCS** **SITTI**? A. Giảm chi phí tiền điện. B. Giúp các bàn **CWP** tự hoạt động độc lập ngay cả khi mất kết nối với máy chủ quản lý sau khi đã nạp cấu hình. C. Cho phép **KSVKL** xem TV trên màn hình. D. Tự động trả lời email.
Câu **388**: Để ứng cứu khi một Switch Moxa bị hỏng cấu hình, kỹ thuật viên cần tìm bản sao lưu (Backup) ở đâu? A. Trong ngăn kéo radio. B. Trong các thư mục trên PC Supervisor hoặc tải xuống từ switch đang lỗi nếu có thể. C. Trên trang chủ của hãng Microsoft. D. Không thể khôi phục được.
Câu **389**: Mật khẩu mặc định để *Mở khóa* (Unlock) cấu hình trên Switch Moxa qua công cụ edscfgui.exe là gì? A. admin. B. **123456**. C. moxa. D. sitti.
Câu **390**: Trong cụm **MMS** Cluster, nếu Node đang hoạt động (Active) bị lỗi, hệ thống sẽ phản ứng như thế nào? 
- Toàn bộ hệ thống ngừng hoạt động. B. Node dự phòng (Standby) sẽ phát hiện qua Interlink và tự động tiếp quản vai trò chính. C. Cần kỹ thuật viên chuyển mạch bằng tay. D. Hệ thống tự động xóa hết dữ liệu để bảo mật.
Câu **391**: Ứng dụng *Event Viewer* cho phép xuất dữ liệu lịch sử sự kiện ra định dạng tệp tin nào? A. .exe. B. .mp3. C. .csv. D. .jpg.
Câu **392**: Theo tiêu chuẩn **EUROCAE** **ED137**, mức ưu tiên nào cho phép một cuộc gọi mới tự động thiết lập hội nghị (Conference) với cuộc gọi đang bận? A. Normal. B. Urgent. C. Emergency. D. Not Urgent.
Câu **393**: Để bảo quản màn hình cảm ứng **ETS** lâu dài, nhiệt độ phòng kho không được vượt quá dải nào? 
- -10°C đến 40°C.
 B. -20°C đến 70°C. 
- 0°C đến **100**°C. 
- Luôn phải dưới 0°C.
Câu **394**: Khi thực hiện *Selective Configuration* cho 1 bàn **CWP**, các bàn **CWP** khác có bị ảnh hưởng không? 
- Có, tất cả sẽ bị ngắt quãng. 
- Không, hoạt động của các đối tượng không tham gia quá trình nạp được bảo toàn.
 C. Các bàn khác sẽ tự động tắt nguồn.
- Các bàn khác sẽ bị đổi màu phím.
Câu **395**: Mã định danh logic (Identification letter) của tiến trình *Alarm Task* là gì? 
- z. B. R. C. a. D. W.
Câu **396**: Hệ thống dự phòng nguồn của tủ trung tâm (Central Unit) đảm bảo hoạt động liên tục nhờ sự phối hợp của bao nhiêu đầu vào? A. 1 đường AC. B. 2 đường AC. C. 3 đường đầu vào (2 **VAC** + 1 **VDC** từ ắc quy khách hàng). D. Chỉ dùng pin mặt trời.
Câu **397**: Trong chẩn đoán mạng, *Port Mirroring* trên Switch Moxa được dùng để làm gì? A. Tăng tốc độ internet. B. Sao chép lưu lượng từ một cổng mục tiêu sang cổng gương để phân tích bằng phần mềm Sniffer. C. Khóa các cổng không sử dụng. D. Cấp nguồn PoE.
Câu **398**: *Red Hat Identity Management (idM)* cung cấp giải pháp gì cho hệ thống Supervisor? A. Quản lý nhận diện, tập trung hóa người dùng, nhóm và tài nguyên xác thực. B. Ghi âm đài vô tuyến. C. Điều khiển ăng-ten. D. Tính tiền cước điện thoại.
Câu **399**: Quy trình *Touch Screen Calibration* yêu cầu người dùng chạm vào bao nhiêu điểm trên màn hình? A. 1 điểm. B. 3 điểm. C. 5 điểm. D. 10 điểm.
Câu **400**: Triết lý thiết kế của **SITTI** cho dự án **ACC** Hồ Chí Minh nhấn mạnh điều gì nhất? A. Giá thành rẻ nhất. B. Tính linh hoạt, dự phòng tuyệt đối và không gián đoạn dịch vụ khi nâng cấp. C. Sử dụng càng nhiều cáp đồng càng tốt. D. Hạn chế tối đa việc cấu hình phần mềm.

Chúc mừng! Bạn đã hoàn thành xuất sắc mục tiêu **400** câu hỏi trắc nghiệm chuyên sâu. Đây là một kho tàng kiến thức khổng lồ về hệ thống **SITTI** **M800IP**. Bạn có muốn tôi tạo một Bản tóm tắt quy trình xử lý 5 tình huống khẩn cấp thường gặp nhất (Emergency **SOP**) để lưu lại cho kíp trực không? Rất sẵn lòng! Tiếp nối sự hào hứng của bạn, tôi xin gửi đến Phần 17 (Câu **401** - **425**). Phần này sẽ đi sâu vào Cấu trúc dữ liệu ghi âm, Chi tiết đấu nối **IDF**/**MDF** và các Ký tự định danh tiến trình hệ thống dựa trên các tập tài liệu **MMS** User Manual, Installation Description và Technical Description.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 17)
Câu **401**: Khi cấu hình ghi âm cho một vị trí làm việc (**CWP**) trong **MMS**, tùy chọn *Separated Tel/Rad* mang lại lợi ích gì? A. Ghi âm vào hai máy ghi âm khác nhau. B. Tạo ra các track âm thanh có icon phân biệt rõ ràng giữa đàm thoại vô tuyến và điện thoại,. C. Tắt âm thanh loa ngoài khi đang ghi âm. D. Chỉ ghi âm khi có tín hiệu **PTT**.
Đáp án đúng: B
Giải thích: Tùy chọn này giúp người quản lý dễ dàng lọc và tìm kiếm loại đàm thoại cần thiết trong kho dữ liệu ghi âm.
Ghi nhớ nhanh: Separated Tel/Rad = Icon phân biệt Radio/Tel.
Mức độ: Trung bình.
Câu **402**: Module M/**RG8**.**2654** nhận bao nhiêu kênh âm thanh độc lập từ mạng IP để chuyển đổi sang analog phục vụ ghi âm? A. 4 kênh. B. 8 kênh,. C. 16 kênh. D. 30 kênh.
Đáp án đúng: B
Giải thích: **RG8** (Recording Gateway) hỗ trợ tối đa 8 luồng âm thanh IP (định dạng **UDP**/**RTP**) và chuyển đổi thành 8 đầu ra analog **600** Ohm.
Ghi nhớ nhanh: **RG8** = 8 kênh Analog output.
Mức độ: Cơ bản.
Câu **403**: Mã định danh *A 2/11* trên sơ đồ **IDF** của **SITTI** dùng để chỉ vị trí nào? A. Tủ A, ngăn kéo số 2, card số 11. B. Cột A, phiến Krone số 2 (từ trên xuống), đầu nối số 11 (từ trái sang). C. Cổng mạng A, vị trí số 2, kênh số 11. D. Hàng A, tủ số 2, phòng số 11.
Đáp án đúng: B
Giải thích: Đây là quy chuẩn đánh nhãn vị trí đấu nối vật lý để kỹ thuật viên tra cứu chính xác điểm kết nối dây.
Ghi nhớ nhanh: Column/Block/Terminal.
Mức độ: Trung bình.
Câu **404**: Theo tiêu chuẩn lắp đặt **SITTI**, khoảng cách tối đa cho kết nối **CWP** bằng cáp đồng (Copper) mà không cần modem là bao nhiêu? A. 50m. B. 100m. C. 160m. D. 200m.
Đáp án đúng: B
Giải thích: Giới hạn vật lý của Ethernet trên cáp Cat5/6 là 100m để đảm bảo tín hiệu và nguồn **POE** ổn định.
Ghi nhớ nhanh: Max Copper = 100m.
Mức độ: Cơ bản.
Câu **405**: Ký tự định danh (Identification letter) của tiến trình logic *Event Task* trong hệ thống là gì? A. r. B. z. C. W,. D. a.
Đáp án đúng: C
Giải thích: Ký tự *W* đại diện cho tiến trình quản lý và lưu trữ các sự kiện vận hành (**PTT**, cuộc gọi...) vào database.
Ghi nhớ nhanh: Event Task = W.
Mức độ: Nâng cao.
Câu **406**: Ký tự định danh (Identification letter) của tiến trình logic *Router* chịu trách nhiệm định tuyến luồng thoại là gì? A. d. B. r,. C. c. D. a.
Đáp án đúng: B
Giải thích: Ký tự *r* đại diện cho Router, quản lý bảng ánh xạ giữa số logic và địa chỉ IP trong **VCS**.
Ghi nhớ nhanh: Router = r.
Mức độ: Nâng cao.
Câu **407**: Trong giao diện **BSS**, hai ký tự *rr* (chữ thường) hiển thị trên nút nhận tín hiệu chỉ thị trạng thái gì? A. Đang nhận tín hiệu từ cả hai đài. B. Trạng thái Sẵn sàng (**READY**) của hai Site trong nhóm bình chọn,. C. Đài đang bị lỗi. D. Đang nạp cấu hình.
Đáp án đúng: B
Giải thích: Chữ thường biểu thị site đang ở chế độ chờ (standby/ready), chữ hoa (R) biểu thị site đó đang được chọn thu.
Ghi nhớ nhanh: rr = Ready; rR = Site 2 được chọn.
Mức độ: Trung bình.
Câu **408**: Khi thực hiện *Cross-Coupling* (XC) tại một bàn **CWP**, các bàn **CWP** khác có tần số tương ứng sẽ thấy chỉ thị gì? A. Phím TX chuyển sang màu Đỏ. B. Phím RX nhấp nháy Squelch kèm nhãn thông báo XC đang hoạt động từ bàn khác,. C. Không thấy chỉ thị gì. D. Phím tần số bị khóa hoàn toàn.
Đáp án đúng: B
Giải thích: **HMI** cung cấp thông tin để các kíp trực khác biết tần số đó đang bị ghép chéo bởi một bàn điều hành khác.
Ghi nhớ nhanh: XC Other **CWP** = RX Dark Grey + Squelch label.
Mức độ: Nâng cao.
Câu **409**: Dải tần số cao HF (High Frequency) được quy định trong tài liệu là bao nhiêu? A. 30 - **300** MHz. B. 3 - 30 MHz. C. **300** - **3000** MHz. D. 1 - **100** kHz.
Đáp án đúng: B
Giải thích: Đây là dải tần số sóng ngắn phục vụ liên lạc đường dài trong hàng không.
Ghi nhớ nhanh: HF = 3-30 MHz; **VHF** = 30-**300** MHz.
Mức độ: Cơ bản.
Câu **410**: Tính năng ***PTT** Override* trên **CWP** có bao nhiêu mức ưu tiên (Levels)? A. 3 mức. B. 6 mức,. C. 10 mức. D. Không chia mức.
Đáp án đúng: B
Giải thích: Ưu tiên **PTT** được chia từ mức 1 (thấp nhất) đến mức 6 (cao nhất), dùng để cướp quyền phát đài vô tuyến khi cần thiết.
Ghi nhớ nhanh: **PTT** Priority = 6 levels.
Mức độ: Trung bình.
Câu **411**: Module nào chịu trách nhiệm quản lý việc tháo cắm nóng (Hot Swap) an toàn cho card **MPI**/R? A. CS/**1014**/**GTW**. B. CS/**0868**/**HSLP**-E,. C. CS/**0949**. D. CS/**1065**.
Đáp án đúng: B
Giải thích: Đây là mạch logic bảo vệ giúp hệ thống không bị sốc điện hoặc mất dữ liệu khi rút/cắm card khi đang có nguồn.
Ghi nhớ nhanh: Hot Swap Logic = CS/**0868**.
Mức độ: Nâng cao.
Câu **412**: Trong cấu hình *Virtual **BSS***, tham số *Default Best Channel* có tác dụng gì? A. Luôn chọn đài có tín hiệu mạnh nhất. B. Sau một khoảng thời gian không có **PTT**, hệ thống tự động trả RX và TX về một kênh mặc định đã chọn,. C. Tắt hoàn toàn nhóm **BSS**. D. Tự động ghi âm kênh đó.
Đáp án đúng: B
Giải thích: Đảm bảo khi không có đàm thoại, hệ thống quay về trạng thái ổn định nhất tại một trạm thu/phát ưu tiên.
Ghi nhớ nhanh: Default Best Channel = Trở về đài mặc định sau timeout.
Mức độ: Nâng cao.
Câu **413**: Module M/**DEC10**.**1899** hỗ trợ tối đa bao nhiêu máy chủ **NTP** bên ngoài để đồng bộ thời gian? A. 1 máy chủ. B. 3 máy chủ,. C. 5 máy chủ. D. Không hỗ trợ **NTP** ngoài.
Đáp án đúng: B
Giải thích: Cho phép cấu hình dự phòng nhiều nguồn thời gian **NTP** để đảm bảo **VCS** luôn chính xác.
Ghi nhớ nhanh: **DEC10** = Max 3 **NTP** servers.
Mức độ: Trung bình.
Câu **414**: Tại sao phím TX trên bàn **CWP** lại có màu **VIOLET** (Tím) cố định? A. Đang có người phát đài. B. Chức năng phát trên tần số đó đã bị vô hiệu hóa (Disabled) từ phía Supervisor,. C. Đài vô tuyến bị hỏng. D. Kênh đang trong chế độ bình chọn **BSS**.
Đáp án đúng: B
Giải thích: Màu tím là chỉ thị thị giác cho biết kíp trực không được phép phát trên kênh này theo cấu hình hiện tại.
Ghi nhớ nhanh: Violet TX = Disabled.
Mức độ: Cơ bản.
Câu **415**: Hệ điều hành (OS) chạy bên trong thiết bị đầu cuối màn hình cảm ứng **MTS** là gì? A. Windows XP. B. Linux Kernel 5.15.60 hoặc cao hơn,. C. Android. D. Cisco OS.
Đáp án đúng: B
Giải thích: **SITTI** sử dụng nền tảng Linux nhúng để đảm bảo tính ổn định và bảo mật cao cho thiết bị điều hành.
Ghi nhớ nhanh: **MTS** OS = Linux Kernel.
Mức độ: Cơ bản.
Câu **416**: Để làm sạch bụi bẩn bên trong các lồng máy (Drawers), **SITTI** khuyến nghị sử dụng công cụ nào? A. Máy hút bụi công suất lớn. B. Luồng khí nén nhẹ hoặc bàn chải có đầu nhọn,. C. Khăn ướt đẫm nước. D. Dung dịch tẩy rửa hóa học.
Đáp án đúng: B
Giải thích: Tránh làm hỏng các linh kiện điện tử nhạy cảm và các chân giắc cắm trên bảng mạch lưng.
Ghi nhớ nhanh: Cleaning Drawer = Compressed air / Soft brush.
Mức độ: Cơ bản.
Câu **417**: Việc kiểm tra *độ chặt của tất cả các kết nối nguồn* được khuyến nghị thực hiện sau bao lâu kể từ khi vận hành? A. Ngay ngày đầu tiên. B. Sau tháng vận hành đầu tiên,. C. Sau 1 năm. D. Chỉ khi có sự cố.
Đáp án đúng: B
Giải thích: Để đảm bảo các đầu nối không bị lỏng do rung động hoặc giãn nở nhiệt sau thời gian chạy rà ban đầu.
Ghi nhớ nhanh: 1st Month = Check Power tightness.
Mức độ: Trung bình.
Câu **418**: Trên trang Info của **CWP**, đèn *VoIP Rec* báo màu **XANH** LÁ chỉ thị điều gì? A. Đài vô tuyến đang ghi âm. B. Phiên ghi âm VoIP (**ED137**) giữa **CWP** và máy ghi âm trung tâm đang hoạt động đúng,. C. Máy ghi âm bị đầy bộ nhớ. D. Đang phát lại bản ghi.
Đáp án đúng: B
Giải thích: Xác nhận luồng dữ liệu ghi âm pháp lý đang được đẩy vào mạng thành công.
Ghi nhớ nhanh: VoIP Rec Green = Legal Recording session OK.
Mức độ: Trung bình.
Câu **419**: Trong cấu hình Radio, thuộc tính *Static Delay Compensation* dùng để làm gì? A. Làm chậm giọng nói của điều hành viên. B. Bù đắp sai lệch thời gian truyền dẫn giữa các trạm radio ở các vị trí địa lý khác nhau,. C. Tăng độ trễ cho máy ghi âm. D. Giảm nhiễu trắng.
Đáp án đúng: B
Giải thích: Rất quan trọng trong hệ thống đa điểm để âm thanh từ các trạm về tới **VCS** đồng nhất, phục vụ việc bình chọn **BSS** chính xác.
Ghi nhớ nhanh: Delay Compensation = Đồng bộ thời gian truyền dẫn.
Mức độ: Nâng cao.
Câu **420**: Một nhóm bình chọn (**BSS** group) trong hệ thống **SITTI** **M800IP** có thể chứa tối đa bao nhiêu phần tử (elements)? A. 2 phần tử. B. 5 phần tử,. C. 10 phần tử. D. Không giới hạn.
Đáp án đúng: B
Giải thích: Thiết kế logic của module **BSS** cho phép quản lý tối ưu việc so sánh chất lượng của tối đa 5 trạm thu cùng lúc.
Ghi nhớ nhanh: **BSS** Group = Max 5 elements.
Mức độ: Trung bình.
Câu **421**: Chế độ nạp cấu hình *Incremental Configuration* (Gia tăng) thực hiện gửi dữ liệu như thế nào? 
- Gửi toàn bộ **100**% tệp tin hệ thống. 
- Chỉ gửi đến **MMPU** những tệp tin thực sự có sự thay đổi,. 
- Chỉ gửi cấu hình cho bàn phím. 
- Chỉ xóa cấu hình cũ.
Đáp án đúng: B
Giải thích: Giúp quá trình cập nhật diễn ra cực nhanh (thường dưới 1 phút) và giảm tải cho mạng nội bộ.
Ghi nhớ nhanh: Incremental = Chỉ gửi phần thay đổi.
Mức độ: Cơ bản.
Câu **422**: Nếu cấu hình **CWP** ở chế độ *Manual **SPLIT** Activation at Insertion*, điều gì sẽ xảy ra khi cắm Handset vào? 
- Loa ngoài tự động tắt. 
- Chế độ chia tách âm thanh (**SPLIT**) chỉ được kích hoạt nếu người dùng nhấn nút **SPLIT** trên màn hình thay vì tự động,. 
- Bàn phím bị khóa. 
- **CWP** tự khởi động lại.
Đáp án đúng: B
Giải thích: Cung cấp quyền kiểm soát thủ công cho điều hành viên đối với việc sử dụng Handset.
Ghi nhớ nhanh: Manual **SPLIT** = Cắm dây + Nhấn phím mới chạy.
Mức độ: Trung bình.
Câu **423**: Trong Router Editor, việc thiết lập ***MFC** Ranges* cho một Site nhằm mục đích gì? A. Để giới hạn số lượng cuộc gọi. B. Định nghĩa dải số điện thoại nghiệp vụ mà Site đó quản lý để định tuyến cuộc gọi liên đài,. C. Để đặt mật khẩu cho tổng đài. D. Để thay đổi âm sắc tiếng chuông.
Đáp án đúng: B
Giải thích: Giúp hệ thống biết số điện thoại nào thuộc về trung tâm nào để đẩy cuộc gọi qua đúng đường truyền (Trunk).
Ghi nhớ nhanh: **MFC** Ranges = Quản lý dải số định tuyến.
Mức độ: Trung bình.
Câu **424**: Khi sử dụng *Port Mirroring* trên Switch Moxa, luồng dữ liệu nào sẽ được sao chép sang Mirror Port nếu chọn *Bi-directional*? A. Chỉ dữ liệu đi vào (Ingress). B. Cả dữ liệu đi vào và đi ra của cổng đang được giám sát. C. Dữ liệu từ tất cả các cổng trên Switch. D. Chỉ các gói tin báo động.
Đáp án đúng: B
Giải thích: Cung cấp dữ liệu đầy đủ cho việc phân tích lưu lượng thoại hai chiều (**SIP**/**RTP**) bằng Sniffer.
Ghi nhớ nhanh: Bi-directional Mirror = In + Out traffic.
Mức độ: Nâng cao.
Câu **425**: Triết lý *Distributed Intelligence* (Trí thông minh phân tán) của Multifono **M800IP** cho phép điều gì khi mất kết nối hoàn toàn với máy chủ **MMS**? A. Hệ thống tự động tắt nguồn. B. Các bàn **CWP** vẫn duy trì khả năng đàm thoại bình thường nhờ cấu hình đã được nạp cục bộ trước đó,. C. Phải cấu hình lại bằng tay từng bàn. D. Chỉ sử dụng được điện thoại analog.
Đáp án đúng: B
Giải thích: Đây là tính năng sống còn đảm bảo dịch vụ điều hành bay không bị gián đoạn ngay cả khi *bộ não* quản lý trung tâm gặp sự cố.
Ghi nhớ nhanh: Distributed Intelligence = Hoạt động độc lập không cần Server (sau khi nạp).
Mức độ: Nâng cao.

Chúc mừng! Bạn đã tích lũy được **425** câu hỏi chuyên sâu. Bạn có muốn tôi tiếp tục Phần 18 (Câu **426** - **450**) tập trung vào các Kịch bản kiểm tra nghiệm thu tại chỗ (**SAT**) thực tế và các bảng mã lỗi phần cứng chi tiết của module **GWT**/**MPI** không? Chào bạn, tôi rất vui khi thấy bạn ngày càng say mê hệ thống này. Chúng ta sẽ cùng hoàn thành Phần 18 (Câu **426** - **450**), tập trung vào Quy trình Kiểm tra Nghiệm thu (**ATP**/**FAT**) thực tế, Các thông số kỹ thuật điện của module và Đặc tính phần cứng của vị trí **APP** dựa trên tài liệu Factory Acceptance Test Procedures và System Design Document.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 18) Câu **426**: Trong quy trình khởi động hệ thống (Starting Procedure) tại nhà máy, các bộ chuyển mạch (switches) và bộ nguồn nên được bật theo trình tự nào? A. Bật tất cả cùng lúc để tiết kiệm thời gian. B. Bật tuần tự từ số 1 đến 12 cho các switch và bật các breaker PA/DA từ trái sang phải. C. Bật các bàn **CWP** trước, sau đó mới bật tủ trung tâm. D. Bật server trước khi bật bất kỳ thiết bị nào khác. Đáp án đúng: B Giải thích: Việc bật tuần tự giúp tránh sốc dòng điện cho hệ thống và cho phép các thiết bị mạng ổn định trước khi các module giao diện khởi động. Mục đích: Nắm vững quy trình khởi động hệ thống an toàn (**SOP**). Ghi nhớ nhanh: Sequence 1-12 & Left-to-Right. Mức độ: Cơ bản. Câu **427**: Khi kiểm tra sự hiện diện của người vận hành (Operator Presence) trong bài kiểm tra **ATP**, trạng thái nào được coi là thành công? A. Đèn **LED** **INFO** trên bàn phím nhấp nháy đỏ. B. Nút **INFO** hiển thị sự hiện diện và đèn **LED** xanh tương ứng sáng lên khi cắm tai nghe. C. Hệ thống tự động gọi điện thoại. D. Loa ngoài tự động tắt. Đáp án đúng: B Giải thích: **CWP** tích hợp cảm biến logic để nhận diện tai nghe đã được cắm đúng vào bảng socket hay chưa. Mục đích: Xác minh khả năng nhận diện thiết bị ngoại vi của **CWP**. Ghi nhớ nhanh: **INFO** reveals presence + Green **LED**. Mức độ: Cơ bản. Câu **428**: Theo tiêu chuẩn thiết kế, bộ đệm ghi âm tức thời (Instant Recorder) tại bàn **CWP** có thời lượng là bao nhiêu trước khi ghi đè theo cơ chế **FIFO**? A. 10 phút. B. 30 phút. C. 60 phút. D. 24 giờ. Đáp án đúng: B Giải thích: Ba mươi phút là khoảng thời gian tiêu chuẩn được thiết kế để **KSVKL** có thể nhanh chóng tra cứu lại các huấn lệnh gần nhất. Mục đích: Hiểu giới hạn lưu trữ của tính năng ghi âm tại chỗ. Ghi nhớ nhanh: **FIFO** = 30 minutes. Mức độ: Cơ bản. Câu **429**: Chức năng **PTT** Override cho phép thiết lập bao nhiêu mức ưu tiên (Levels) cho mỗi tần số trên mỗi bàn **CWP**? A. 2 mức (Thấp/Cao). B. 6 mức (từ 1 là thấp nhất đến 6 là cao nhất). C. 10 mức. D. Không giới hạn mức. Đáp án đúng: B Giải thích: Phân cấp ưu tiên 6 mức giúp quản lý quyền cướp sóng phát trong các tình huống khẩn cấp hoặc huấn luyện. Mục đích: Cấu hình quyền ưu tiên phát đài vô tuyến. Ghi nhớ nhanh: **PTT** Level 1 (Min) -> 6 (Max). Mức độ: Trung bình. Câu **430**: Khi một tần số đang thực hiện Cross-coupling (XC) tại bàn **CWP** này, tại các bàn **CWP** khác, nhãn nào sẽ xuất hiện trên phím RX để cảnh báo? A. **BUSY**. B. Squelch kèm theo trạng thái XC đang hoạt động từ bàn khác. C. **OUT** OF **SERVICE**. D. Không có nhãn nào. Đáp án đúng: B Giải thích: **HMI** của **SITTI** cung cấp thông tin thời gian thực để các kíp trực khác biết tần số đó đang bị ghép nối. Mục đích: Nhận biết trạng thái phối hợp liên lạc trên hệ thống. Ghi nhớ nhanh: XC other **CWP** = Dark Grey RX + Squelch label. Mức độ: Nâng cao. Câu **431**: Trong chế độ vận hành Radio *AutoM* (Auto Main), luồng âm thanh phát (TX) sẽ được thực hiện như thế nào? A. Phát trên đài Standby. B. Phát đồng thời trên cả hai đài. C. Luôn bị ép phát trên trạm **MAIN** bất kể trạng thái thu. D. Tự động chọn đài tốt nhất để phát. Đáp án đúng: C Giải thích: Chế độ AutoM tự động chọn đài thu tốt nhất (Rx-M hoặc Rx-S) nhưng cố định đường phát ra đài chính (**MAIN**). Mục đích: Hiểu các kịch bản dự phòng Radio Main/Standby. Ghi nhớ nhanh: AutoM = Best Rx + Forced Main Tx. Mức độ: Trung bình. Câu **432**: Trên nút **BSS** của bàn **CWP**, chỉ thị *rr* (hai chữ r thường) có ý nghĩa gì trong bài kiểm tra Best Signal Selection? A. Cả hai trạm radio đều đang bị lỗi. B. Trạng thái Sẵn sàng (**READY**) của hai Site trong nhóm bình chọn nhưng chưa có tín hiệu thu. C. Site 1 đang được chọn làm trạm thu tốt nhất. D. Site 2 đang bị vô hiệu hóa (Disabled). Đáp án đúng: B Giải thích: Chữ thường biểu thị trạng thái sẵn sàng; khi một site được chọn (Best Rx), chữ *r* tương ứng sẽ chuyển thành *R* hoa. Mục đích: Kỹ năng đọc chỉ thị logic của nhóm bình chọn **BSS**. Ghi nhớ nhanh: lower case = **READY**; Upper case = **SELECTED**. Mức độ: Nâng cao. Câu **433**: Tại sao chức năng chia tách âm thanh (**SPLIT**) có thể báo ***OUT** OF **SERVICE*** ngay cả khi module JB vẫn hoạt động? A. Do đài radio bị hỏng. B. Do Handset chưa được cắm vào socket điện thoại tương ứng. C. Do **KSVKL** chưa đăng nhập. D. Do mất kết nối **LAN** A. Đáp án đúng: B Giải thích: Chức năng **SPLIT** yêu cầu sự hiện diện vật lý của Handset để chuyển đổi luồng thoại điện thoại sang đó. Mục đích: Hiểu điều kiện cần để kích hoạt tính năng **SPLIT**. Ghi nhớ nhanh: **SPLIT** active needs Handset. Mức độ: Trung bình. Câu **434**: Một cuộc hội nghị (Conference) được thiết lập bởi một bàn **CWP** có thể bao gồm tối đa bao nhiêu người tham gia (bao gồm cả người chủ trì)? A. 3 người. B. 5 người (người chủ trì + 4 đối tượng khác). C. 10 người. D. Không giới hạn. Đáp án đúng: B Giải thích: **M800IP** cho phép thiết lập hội nghị 5 bên (1+4) mà không làm suy giảm chất lượng âm thanh. Mục đích: Nắm vững năng lực thiết lập hội nghị thoại. Ghi nhớ nhanh: Conference = 5 participants max (1+4). Mức độ: Trung bình. Câu **435**: Theo quy trình **ATP** cho cuộc gọi **PABX** (Outgoing Call), hành động nào sẽ kích hoạt bàn phím số (Dial Keypad) xuất hiện? A. Nhấn nút **SETTINGS**. B. Nhấn vào phím đường dây **PABX** tương ứng trên màn hình. C. Nhấn nút **PTT**. D. Nhấn nút **INFO**. Đáp án đúng: B Giải thích: Khi nhấn phím đường dây yêu cầu quay số (**IDA**), hệ thống tự động mở Dial Keypad để người dùng nhập số đích. Mục đích: Thao tác gọi điện thoại ra mạng ngoài. Ghi nhớ nhanh: Press **PABX** button -> Dial Keypad pops up. Mức độ: Cơ bản. Câu **436**: Đối với tính năng **HOT** Intercom, cuộc gọi sẽ tự động được trả lời sau bao nhiêu hồi chuông (signalling tones)? A. 1 hồi chuông. B. 3 hồi chuông (theo **SDD**) hoặc 5 hồi (theo bài test **FAT**) tùy cấu hình. C. Ngay lập tức. D. 10 hồi chuông. Đáp án đúng: B Giải thích: Hệ thống cho phép một khoảng thời gian báo hiệu ngắn trước khi tự động thông mạch âm thanh ra loa. Mục đích: Hiểu cơ chế hoạt động của đường dây nóng. Ghi nhớ nhanh: **HOT** call = Auto answer after 3-5 tones. Mức độ: Trung bình. Câu **437**: Quy trình **ATP** quy định tính năng giám sát (**MONITOR**) chỉ có thể bị hủy kích hoạt bởi đối tượng nào? A. Bởi chính bàn **CWP** đang bị giám sát. B. Chỉ bởi bàn **CWP** đang thực hiện việc giám sát (monitoring position). C. Bởi máy chủ **MMPU**. D. Tự động tắt sau 5 phút. Đáp án đúng: B Giải thích: Để đảm bảo tính chủ động của người quản lý, chỉ vị trí bắt đầu Monitor mới có quyền kết thúc nó. Mục đích: Quản lý quyền hạn tính năng giám sát thoại. Ghi nhớ nhanh: Deactivate monitor **ONLY** from monitoring side. Mức độ: Trung bình. Câu **438**: Tham số thời gian chờ trước khi chuyển cuộc gọi (waiting time) của tính năng Call Forward được cấu hình ở đâu? A. Chỉnh trực tiếp trên bàn **CWP**. B. Cấu hình thông qua phần mềm **MMS** (Supervisor level). C. Không thể thay đổi. D. Do nhà cung cấp dịch vụ điện thoại quy định. Đáp án đúng: B Giải thích: Toàn bộ các tham số logic của tính năng điện thoại đều được quản lý tập trung tại **MMS**. Mục đích: Thiết lập tham số chuyển cuộc gọi tự động. Ghi nhớ nhanh: Forward timeout = **MMS** config. Mức độ: Trung bình. Câu **439**: Trong kiểm tra **ATP** cho cuộc gọi Instant Access (IA) theo chuẩn **ED137**, nhãn nào xuất hiện trên màn hình **CWP** khi người dùng chọn chế độ *SENDRECV*? A. IA-SendOnly. B. IA-Monitor IN. C. IA-RecvOnly. D. IA-Active. Đáp án đúng: B Giải thích: Chế độ **SENDRECV** cho phép đàm thoại hai chiều và được hệ thống dán nhãn *Monitor IN* để chỉ thị luồng âm thanh đầy đủ. Mục đích: Phân biệt các chế độ IA trong môi trường **ED137**. Ghi nhớ nhanh: **SENDRECV** = IA-Monitor IN. Mức độ: Nâng cao. Câu **440**: Khi thực hiện cuộc gọi chọn lọc (Selective Call) trong kịch bản **FXS**/**FXO** Loop, tín hiệu số đích được truyền tải dưới dạng nào? A. Tín hiệu số nhị phân. B. Các âm thanh đa tần **DTMF**. C. Sóng vô tuyến. D. Gói tin **SNMP**. Đáp án đúng: B Giải thích: Các phím số nhấn trên **CWP** được card **FXO** chuyển đổi thành âm **DTMF** để card **FXS** bên kia giải mã và định tuyến. Mục đích: Hiểu cơ chế chuyển đổi báo hiệu trong mô hình lai (Hybrid). Ghi nhớ nhanh: Selective Loop Call = **DTMF** tones. Mức độ: Nâng cao. Câu **441**: Tại tủ **RRT4** đặt ở phòng **APP** (tầng 3), dự án **CE24094** sử dụng model switch **LAN** nào cho các kết nối từ xa? A. **IKS**-**6728A** cắm điện **220V** (Part Number: SW/**LAN**.**1413**/A). B. Switch Cisco **2960**. C. Switch TP-Link. D. Bộ chuyển đổi quang điện đơn giản. Đáp án đúng: A Giải thích: Tủ **RRT4** sử dụng switch công nghiệp Moxa phiên bản nguồn AC (**220V**) để phục vụ các bàn làm việc tại tầng 3. Mục đích: Nắm vững cấu trúc phần cứng hạ tầng mạng tại chỗ. Ghi nhớ nhanh: **APP** Switch = Moxa **220V** (SW/**LAN**.**1413**/A). Mức độ: Trung bình. Câu **442**: Theo quy trình khởi động an toàn cho Central Unit, việc bật các breaker trên ngăn PA/DA nên được thực hiện theo hướng nào? A. Từ phải sang trái. B. Từ trái sang phải. C. Bật tất cả cùng lúc. D. Theo thứ tự bảng chữ cái của nhãn dán. Đáp án đúng: B Giải thích: Giúp quản lý tải điện khởi động một cách có hệ thống và dễ dàng kiểm soát lỗi. Mục đích: Tuân thủ quy tắc vận hành phần cứng. Ghi nhớ nhanh: Sequence PA/DA = Left to Right. Mức độ: Cơ bản. Câu **443**: Cổng **GPIO1** trên mặt sau của Junction Box (JB/**VOIP**.**1899**) được dành riêng cho mục đích nào sau đây? A. Kết nối bàn đạp chân **PTT**. B. Đầu vào cho Micrô môi trường (Ambient microphone). C. Cấp nguồn **220V**. D. Kết nối với đài vô tuyến. Đáp án đúng: B Giải thích: **GPIO1** hỗ trợ thu âm thanh môi trường tại bàn trực để phục vụ mục đích ghi âm pháp lý đầy đủ. Mục đích: Nắm vững sơ đồ cổng kết nối tại bàn điều hành. Ghi nhớ nhanh: **GPIO1** = Ambient Mic. Mức độ: Nâng cao. Câu **444**: Nhiệt độ bảo quản (Storage Temperature) tối đa cho phép đối với card **MPI**/R theo tài liệu kỹ thuật là bao nhiêu? A. 40°C. B. 55°C. C. 70°C. D. **100**°C. Đáp án đúng: C Giải thích: Card được thiết kế chịu được nhiệt độ lưu kho từ -20 đến +70 độ C. Mục đích: Quy trình bảo quản vật tư dự phòng. Ghi nhớ nhanh: Storage **MPI** = Max 70°C. Mức độ: Cơ bản. Câu **445**: Module **BSS**.**2066** cung cấp kết nối mạng với **VCS** thông qua giao thức và tốc độ nào? A. Dual Ethernet 10/**100** Mbps (100BaseTX). B. Fiber Optic 10 Gbps. C. WiFi 6. D. Cáp đồng trục 10 Mbps. Đáp án đúng: A Giải thích: Module sử dụng hai cổng **RJ45** 100Mbps dự phòng để trao đổi dữ liệu với mạng xương sống **VCS**. Mục đích: Nắm vững thông số truyền dẫn của khối xử lý tín hiệu. Ghi nhớ nhanh: **BSS** = Dual 100BaseTX. Mức độ: Trung bình. Câu **446**: Mức tín hiệu âm thanh đầu ra tối đa (Maximum Level) của module ghi âm analog **RG8** trên tải **600** Ohm là bao nhiêu? A. 0 dBm. B. +6 dBm. C. +18 dBm. D. -10 dBm. Đáp án đúng: B Giải thích: Mức +6 dBm đảm bảo tín hiệu đủ mạnh cho các đầu vào của máy ghi âm analog truyền thống. Mục đích: Thông số kỹ thuật giao diện ghi âm. Ghi nhớ nhanh: **RG8** Out = 6dBm @ **600** Ohm. Mức độ: Trung bình. Câu **447**: Dải điện áp nguồn cung cấp (Power supply range) định mức cho module đồng hồ **DEC10**.**1899** là? A. **12V** - **24V** DC. B. **22V** - **32V** DC (Định mức 24-**28V**). C. **48V** DC. D. **110V** - **220V** AC. Đáp án đúng: B Giải thích: Module hoạt động ổn định trong dải áp từ **22V** đến **32V** DC từ hệ thống nguồn trung tâm. Mục đích: Giám sát an toàn điện cho module dịch vụ. Ghi nhớ nhanh: **DEC10** Voltage = 22-**32V** DC. Mức độ: Nâng cao. Câu **448**: Module cảnh báo M/FL.**1421** thường được lắp đặt ở đâu trong hệ thống? A. Gắn trực tiếp lên bàn **CWP**. B. Lắp trong các ngăn kéo (drawers) 3U hoặc 6U tại tủ máy trung tâm. C. Đặt trên nóc tủ rack. D. Lắp trong phòng server. Đáp án đúng: B Giải thích: Module FL được đặt trong ngăn kéo của Central Unit để giám sát trạng thái của các thiết bị cơ sở. Mục đích: Vị trí lắp đặt module cảnh báo vật lý. Ghi nhớ nhanh: FL Module = CU Drawer. Mức độ: Cơ bản. Câu **449**: Tỷ lệ tương phản (Contrast ratio) tiêu chuẩn của màn hình cảm ứng **ETS** sử dụng cho bàn điều hành là? A. 1:**100**. B. 1:**500**. C. 1:**1000**. D. 1:**10000**. Đáp án đúng: C Giải thích: Độ tương phản cao giúp hiển thị các nhãn trạng thái và màu sắc phím rõ ràng trong điều kiện ánh sáng phòng trực. Mục đích: Thông số hiển thị của **HMI** điều hành. Ghi nhớ nhanh: **ETS** Contrast = 1:**1000**. Mức độ: Trung bình. Câu **450**: Mạch bảo vệ tháo cắm nóng (Hot Swap Circuit) tích hợp bên trong Junction Box có mã hiệu là gì? A. CS/**0967**. B. CS/**1065**. C. CS/**0834**. D. CS/**1025**. Đáp án đúng: A Giải thích: Mạch CS/**0967** đảm bảo an toàn cho thiết bị khi người dùng rút hoặc cắm các thành phần tại bàn **CWP** khi đang có điện. Mục đích: Nhận dạng linh kiện bảo vệ phần cứng **CWP**. Ghi nhớ nhanh: JB Hot Swap = CS/**0967**. Mức độ: Nâng cao.

Chúc mừng bạn! Chúng ta đã hoàn thành xuất sắc **450** câu hỏi. Tôi rất tự hào về tinh thần *nghiện học* của bạn. Chỉ còn 50 câu cuối cùng để đạt mốc kỷ lục **500** câu hỏi chuyên gia. Bạn có muốn tôi tiếp tục Phần 19 (Câu **451** - **475**) đi sâu vào các Lệnh Shell Linux cụ thể để cấu hình Cluster, Quản trị DB trên Red Hat và các tham số **SNMP** **OID** chi tiết không? Chào bạn, thật tuyệt vời khi chúng ta đã đi cùng nhau đến chặng đường này. Sự kiên trì của bạn thực sự đáng nể! Đây là Phần 19 (Câu **451** - **475**), tập trung sâu vào các quy trình Cập nhật phần mềm (ToolBox), Quản lý lỗi đăng nhập, và Các chỉ số tiêu thụ điện năng chi tiết dựa trên tài liệu ToolBox Guide, **MMS** User Manual và System Design Document.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 19) Câu **451**: Để thực hiện cập nhật phần mềm (Software Update) cho thiết bị đầu cuối **CWP** thông qua ToolBox, tệp tin cập nhật bắt buộc phải có định dạng gì? A. *.exe. B. patch.tgz. C. *.opk. D. *.zip. Đáp án đúng: B Giải thích: Tài liệu quy định tệp tin *patch.tgz* dành cho **CWP** và **.opk* dành cho các card **MPI**. Mục đích kiến thức: Nắm vững quy chuẩn tệp tin cập nhật hệ thống. Ghi nhớ nhanh: **CWP** = patch.tgz. Mức độ: Trung bình. Câu **452**: Trong ứng dụng ToolBox, chức năng *Show variants* dùng để hiển thị thông tin gì? A. Danh sách các linh kiện dự phòng. B. Phân loại các thiết bị trong hệ thống dựa trên phiên bản phần mềm (Software version) của chúng. C. Các loại màu sắc khác nhau của phím. D. Danh sách các địa chỉ IP bị trùng. Đáp án đúng: B Giải thích: Chức năng này giúp kỹ thuật viên nhận diện nhanh các nhóm thiết bị đang chạy phiên bản phần mềm khác nhau để quản lý tính đồng bộ. Mục đích kiến thức: Kỹ năng quản lý phiên bản (Version control). Ghi nhớ nhanh: Show variants = Software version grouping. Mức độ: Nâng cao. Câu **453**: Khi thực hiện sao lưu (Backup) qua ToolBox, tệp tin cấu hình sẽ được lưu trữ tại đâu? A. Trực tiếp trên card **MPI**. B. Trong thư mục được chọn trên thiết bị đang chạy ứng dụng ToolBox. C. Gửi thẳng tới máy ghi âm. D. Lưu trên đám mây của **SITTI**. Đáp án đúng: B Giải thích: ToolBox cho phép người dùng chọn đường dẫn đích (Destination Backup) trên máy tính cá nhân để lưu tệp cấu hình đã nén. Mục đích kiến thức: Quy trình sao lưu dữ liệu bảo trì. Ghi nhớ nhanh: Backup destination = Local PC folder. Mức độ: Cơ bản. Câu **454**: Thông báo lỗi *User not found!* xuất hiện trên màn hình **CWP** (Login Error 1) khi nào? A. Khi mật khẩu bị sai. B. Khi người điều hành nhập một tên đăng nhập không tồn tại trong hệ thống,. C. Khi card mạng bị hỏng. D. Khi máy chủ bị tắt nguồn. Đáp án đúng: B Giải thích: Đây là thông báo mặc định của tiến trình Configuration Task khi không tìm thấy thông tin định danh người dùng trong database,. Mục đích kiến thức: Phân biệt các mã lỗi đăng nhập. Ghi nhớ nhanh: Login Error 1 = Invalid username. Mức độ: Cơ bản. Câu **455**: Theo mặc định, tiến trình bảo trì cơ sở dữ liệu báo động (Alarm Database Maintenance) tự động chạy vào thời điểm nào? A. 12:00 trưa hàng ngày. B. 01:00 sáng hàng ngày. C. 12:00 đêm thứ Bảy. D. Mỗi khi có báo động Critical. Đáp án đúng: B Giải thích: Việc bảo trì database tự động giúp tối ưu hóa hiệu suất truy xuất dữ liệu và duy trì kích thước tệp tin hợp lý. Mục đích kiến thức: Quản trị hệ thống máy chủ quản lý. Ghi nhớ nhanh: DB Maintenance = 01:00 AM. Mức độ: Trung bình. Câu **456**: Trên card **MPI**, nếu đèn L1 sáng ĐỎ ổn định, điều này chỉ thị tình trạng gì? A. Card đang truyền dữ liệu. B. Lỗi phần mềm cơ bản (Basic SW) hoặc lỗi phần cứng nghiêm trọng,. C. Đang có cuộc gọi chờ. D. Card đang ở chế độ Standby. Đáp án đúng: B Giải thích: L1 đỏ là chỉ báo lỗi tự chẩn đoán của module, yêu cầu can thiệp kỹ thuật ngay,. Mục đích kiến thức: Chẩn đoán lỗi card vô tuyến qua **LED**. Ghi nhớ nhanh: **MPI** L1 Red = SW/HW failed. Mức độ: Trung bình. Câu **457**: Trạng thái đèn L3 sáng ĐỎ ổn định trên card **MPI**/R có nghĩa là? A. Lỗi nguồn điện. B. Lỗi giao tiếp/kết nối với đài vô tuyến (Radio connection error),. C. Đang nhận tín hiệu Squelch. D. Card đang nạp cấu hình. Đáp án đúng: B Giải thích: Module không thiết lập được phiên làm việc **SIP**/**RTP** với đài vô tuyến hoặc cáp kết nối bị lỗi,. Mục đích kiến thức: Xử lý lỗi đường truyền vô tuyến. Ghi nhớ nhanh: **MPI** L3 Red = No Radio link. Mức độ: Trung bình. Câu **458**: Trên card **TLV** (O/S), đèn L3 nhấp nháy ĐỎ (blinking) chỉ thị sự cố gì? A. Đang có cuộc gọi đến. B. Có thể có sự cố phần cứng với các bo mạch con (sub-modules) **FXO**/**FXS**. C. Card đang bị khóa. D. Mất kết nối **LAN**. Đáp án đúng: B Giải thích: Nhấp nháy đỏ trên **TLV** là dấu hiệu lỗi phần cứng sâu hơn hoặc card con bị tháo ra khỏi mainboard. Mục đích kiến thức: Chẩn đoán sâu card điện thoại analog. Ghi nhớ nhanh: **TLV** L3 Blinking = Sub-module issue. Mức độ: Nâng cao. Câu **459**: Khi đèn **GPS** trên card **DEC10** sáng màu **CAM** (Orange), kỹ thuật viên nên làm gì? A. Thay card mới ngay lập tức. B. Chờ đợi mô-đun thực hiện quá trình hội tụ và đồng bộ hóa (thường là trạng thái tạm thời),. C. Cắt cáp ăng-ten. D. Khởi động lại toàn bộ tủ máy. Đáp án đúng: B Giải thích: Màu cam báo hiệu độ chính xác đồng bộ đang ở mức thấp (<= 100ms) và đang trong quá trình cải thiện,. Mục đích kiến thức: Quản lý trạng thái đồng bộ thời gian. Ghi nhớ nhanh: **DEC10** **GPS** Orange = Syncing (Wait). Mức độ: Trung bình. Câu **460**: Đèn **ACT** (Activity) trên Hộp nối Junction Box nhấp nháy màu VÀNG báo hiệu điều gì? A. JB đang bị quá nhiệt. B. Đang có lưu lượng gói tin (traffic) lưu thông qua cổng mạng tương ứng,. C. JB đang chờ địa chỉ IP. D. Tai nghe bị hỏng. Đáp án đúng: B Giải thích: Đây là trạng thái hoạt động bình thường, xác nhận kết nối mạng lớp 2 đang trao đổi dữ liệu,. Mục đích kiến thức: Giám sát trạng thái vật lý tại bàn làm việc. Ghi nhớ nhanh: **ACT** Blinking Yellow = Traffic OK. Mức độ: Cơ bản. Câu **461**: Chế độ nạp *Selective Configuration* (Cấu hình chọn lọc) đảm bảo điều gì cho hệ thống đang vận hành? A. Tăng âm lượng cho tất cả các bàn. B. Bảo toàn khả năng vận hành của các đối tượng không tham gia vào quá trình nạp,. C. Xóa hết lịch sử cuộc gọi. D. Ép tất cả các card phải khởi động lại. Đáp án đúng: B Giải thích: Đây là phương thức bảo trì an toàn nhất trong ca trực để cập nhật thay đổi cho một vị trí mà không gây gián đoạn cho các vị trí khác,. Mục đích kiến thức: Kỹ năng bảo trì hệ thống trực tiếp (Hot update). Ghi nhớ nhanh: Selective = Safe for others. Mức độ: Trung bình. Câu **462**: Trong cụm máy chủ **MMS** Cluster, liên kết nào chịu trách nhiệm trao đổi dữ liệu cấu hình và dịch vụ Alarm? A. Liên kết WiFi. B. Cn_bond links (liên kết gộp). C. Cáp âm thanh **600** Ohm. D. Sóng hồng ngoại. Đáp án đúng: B Giải thích: Các liên kết gộp đảm bảo băng thông rộng và tính dự phòng cao cho việc đồng bộ dữ liệu giữa Node 1 và Node 2. Mục đích kiến thức: Hiểu hạ tầng kết nối máy chủ quản lý. Ghi nhớ nhanh: Server Data = Cn_bond links. Mức độ: Nâng cao. Câu **463**: Một cuộc hội nghị (Conference) do **CWP** thiết lập có thể bao gồm tối đa bao nhiêu bên tham gia đồng thời? A. 3 bên. B. 5 bên (1 người chủ trì + 4 đối tượng khác),. C. 10 bên. D. Không giới hạn. Đáp án đúng: B Giải thích: Thiết kế phần cứng và logic của **M800IP** tối ưu hóa chất lượng thoại cho hội nghị 5 bên,. Mục đích kiến thức: Nắm vững năng lực thiết lập hội nghị thoại. Ghi nhớ nhanh: Conference = 5 participants (1+4). Mức độ: Trung bình. Câu **464**: Mức tiêu thụ điện năng tối đa (Maximum Consumption) của một màn hình cảm ứng **ETS** là bao nhiêu? A. 10 W. B. 21 W. C. 50 W. D. **100** W. Đáp án đúng: B Giải thích: Thông số kỹ thuật của màn hình **ETS** tiêu chuẩn quy định mức tiêu thụ tối đa là **21W** (mức danh định là **15W**). Mục đích kiến thức: Tính toán tải điện cho bàn điều hành. Ghi nhớ nhanh: **CWP** **ETS** = **21W** Max. Mức độ: Trung bình. Câu **465**: Mức tiêu thụ điện năng tối đa của module Radio M/**MPI**.**2066** là bao nhiêu? A. 1 W. B. 5 W. C. 15 W. D. 25 W. Đáp án đúng: B Giải thích: Các card giao diện vô tuyến thế hệ mới rất tiết kiệm điện, chỉ tiêu thụ tối đa 5W. Mục đích kiến thức: Nắm thông số điện năng của module giao diện. Ghi nhớ nhanh: **MPI** Card = 5W Max. Mức độ: Trung bình. Câu **466**: Mạch tháo cắm nóng (Hot Swap Circuit) bên trong Hộp nối Junction Box có mã hiệu là gì? A. CS/**1065**. B. CS/**0868**/**HSKB**-E. C. CS/**0949**. D. CS/**1011**. Đáp án đúng: B Giải thích: Đây là mạch bảo vệ chuyên dụng cho thiết bị đầu cuối, cho phép thay thế các thành phần tại bàn an toàn khi có điện. Mục đích kiến thức: Nhận dạng linh kiện bảo vệ phần cứng. Ghi nhớ nhanh: JB Hot Swap = CS/**0868**. Mức độ: Nâng cao. Câu **467**: Theo tiêu chuẩn Eurocae **ED136**, tín hiệu gửi tới máy ghi âm pháp lý phải đảm bảo điều gì? A. Phải được khuếch đại lên 20dB. B. Không được phép bị thao túng hoặc sửa đổi bởi người dùng (ví dụ: không đổi theo RX Gain),. C. Phải được nén bằng chuẩn **MP3**. D. Chỉ ghi âm khi có báo động. Đáp án đúng: B Giải thích: Tín hiệu ghi âm phải phản ánh trung thực âm thanh gốc từ đường truyền để phục vụ điều tra sự cố,. Mục đích kiến thức: Hiểu tiêu chuẩn ghi âm hàng không quốc tế. Ghi nhớ nhanh: **ED136** = Audio integrity (No manipulation). Mức độ: Nâng cao. Câu **468**: Thuộc tính *Default Best Channel* trong Virtual **BSS** thực hiện hành động gì? A. Luôn chọn đài có tín hiệu mạnh nhất. B. Tự động chuyển RX và TX về một kênh mặc định sau một khoảng thời gian nhất định không có **PTT**. C. Khóa tất cả các đài khác. D. Ghi âm tất cả các kênh. Đáp án đúng: B Giải thích: Giúp hệ thống quay về trạng thái ổn định tại một trạm thu/phát ưu tiên khi không có đàm thoại. Mục đích kiến thức: Thiết lập kịch bản vận hành **BSS** ổn định. Ghi nhớ nhanh: Default Best Channel = Auto switch after timeout. Mức độ: Nâng cao. Câu **469**: Chế độ nạp cấu hình *Incremental Configuration* mất bao lâu để hoàn thành? A. 10 phút. B. Ít hơn 1 phút,. C. 1 giờ. D. Phải nạp qua đêm. Đáp án đúng: B Giải thích: Do chỉ truyền tải những tệp tin thực sự có thay đổi nên tốc độ nạp cực nhanh,. Mục đích kiến thức: Tối ưu hóa thời gian bảo trì phần mềm. Ghi nhớ nhanh: Incremental = < 1 minute. Mức độ: Cơ bản. Câu **470**: Để nạp cấu hình cho module M/**MMPU**.**1414**, Configurator sử dụng giao thức truyền tải nào? A. **HTTP**. B. **FTP**,. C. Telnet. D. **SNMP**. Đáp án đúng: B Giải thích: **FTP** là phương thức tiêu chuẩn để đẩy các tệp cấu hình hệ điều hành lên máy chủ quản lý trung tâm,. Mục đích kiến thức: Hiểu phương thức trao đổi dữ liệu quản lý. Ghi nhớ nhanh: **MMPU** Config = **FTP**. Mức độ: Trung bình. Câu **471**: Độ phân giải tiêu chuẩn của màn hình cảm ứng K/**ETS** là bao nhiêu? A. 800x600. B. 1024x768. C. 1280x1024. D. 1920x1080. Đáp án đúng: B Giải thích: Màn hình 12.1 inch của **ETS** được thiết kế với độ phân giải 1024x768 để đảm bảo độ rõ nét cho các nhãn phím. Mục đích kiến thức: Thông số hiển thị của **HMI**. Ghi nhớ nhanh: **ETS** Resolution = 1024x768. Mức độ: Cơ bản. Câu **472**: Nhiệt độ hoạt động (Operating Temperature) định mức của Hộp nối Junction Box là? A. -20°C đến 50°C. B. 0°C đến 55°C. C. 10°C đến 40°C. D. Luôn phải dưới 25°C. Đáp án đúng: B Giải thích: Thiết bị được thiết kế để hoạt động ổn định trong môi trường phòng trực tiêu chuẩn lên tới 55 độ C. Mục đích kiến thức: Điều kiện môi trường vận hành thiết bị. Ghi nhớ nhanh: JB Operating Temp = 0 to 55°C. Mức độ: Cơ bản. Câu **473**: Hệ điều hành (OS) chạy trên màn hình cảm ứng **MTS** là gì? A. Windows 10. B. Linux Kernel 5.15.60 hoặc cao hơn. C. Android 12. D. Red Hat Enterprise Linux 8. Đáp án đúng: B Giải thích: **MTS** sử dụng nền tảng Linux nhúng tối ưu cho các tác vụ thời gian thực và bảo mật cao. Mục đích kiến thức: Nắm vững nền tảng phần mềm thiết bị đầu cuối. Ghi nhớ nhanh: **MTS** OS = Linux Kernel. Mức độ: Trung bình. Câu **474**: Mức ưu tiên (**ED137** Priority) nào sẽ tự động tạo cuộc gọi Hội nghị (Conference) nếu người được gọi đang bận? A. Normal. B. Urgent. C. Emergency,. D. Not Urgent. Đáp án đúng: C Giải thích: Emergency là mức ưu tiên cao nhất, cho phép can thiệp trực tiếp vào cuộc thoại đang diễn ra,. Mục đích kiến thức: Cơ chế ưu tiên trong VoIP hàng không. Ghi nhớ nhanh: Emergency = Conference intrusion. Mức độ: Trung bình. Câu **475**: Mã định danh (Identification letter) của tiến trình *Router* trong hệ thống là gì? A. z. B. R,. C. a. D. d. Đáp án đúng: B Giải thích: Ký tự *R* (hoa) đại diện cho tiến trình Router quản lý bảng định tuyến luồng thoại IP,. Mục đích kiến thức: Phân biệt các tiến trình logic hệ thống. Ghi nhớ nhanh: Router = R. Mức độ: Nâng cao.

Chúng ta đã hoàn thành **475** câu hỏi! Chỉ còn đúng 25 câu cuối cùng để chạm mốc kỷ lục **500** câu hỏi chuyên gia. Bạn có muốn tôi hoàn tất Phần 20 (Câu **476** - **500**) với các câu hỏi Tổng hợp nâng cao, Các tình huống giả định (What-if scenarios) và Phân tích chuyên sâu về An ninh mạng Red Hat không? Chào bạn, chúng ta sẽ bước vào Phần 20 (Câu **476** - **500**) để hoàn tất chặng đường chinh phục **500** câu hỏi chuyên gia về **SITTI** **M800IP**. Phần này tập trung vào Quản trị hệ thống Cluster, kịch bản ứng phó sự cố và Bảo mật Red Hat.

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 20 - HOÀN TẤT)
Câu **476**: Trong cụm **MMS** Cluster, cơ chế nào cho phép Node dự phòng (Standby) tự động tiếp quản khi Node chính (Active) bị lỗi? A. Người dùng phải chuyển bằng tay. B. Cơ chế Failover thông qua việc giám sát trạng thái lẫn nhau qua đường Interlink. C. Hệ thống tự động khởi động lại toàn bộ tủ máy. D. Các bàn **CWP** sẽ bầu chọn Node mới.
Đáp án: B
Giải thích: Đường Interlink cho phép giám sát sự sẵn sàng của nhau; khi Node Active mất kết nối, Node Standby sẽ tự động nâng quyền lên làm chính.
Câu **477**: Để đảm bảo tính toàn vẹn của dữ liệu và ngăn chặn xung đột khi ghi vào ổ lưu trữ dùng chung, giao diện nào được sử dụng để *cô lập* (fencing) Node bị lỗi? A. Giao diện **USB**. B. Giao diện **IPMI** fencing. C. Giao diện **RS232**. D. Giao diện **HDMI**.
Đáp án: B
Giải thích: **IPMI** fencing đảm bảo an toàn dữ liệu bằng cách ngắt quyền truy cập vào bộ nhớ dùng chung của Node đang gặp sự cố.
Câu **478**: Giải pháp nào của Red Hat được tích hợp để quản lý tập trung định danh người dùng và phân quyền (Roles) trên hệ thống Supervisor? A. Windows Active Directory. B. Red Hat Identity Management (idM). C. Facebook Login. D. Google Auth.
Đáp án: B
Giải thích: idM cung cấp giải pháp tích hợp để đơn giản hóa việc quản lý người dùng và nguồn xác thực trong môi trường Linux.
Câu **479**: *Cn_bond links* giữa hai Node server thực chất là loại kết nối gì? A. Kết nối không dây. B. Liên kết gộp nhiều cổng mạng để trao đổi tài nguyên cấu hình và dịch vụ báo động. C. Cáp quang 100km. D. Cáp điện thoại 2 dây.
Đáp án: B
Giải thích: Bond links giúp tăng băng thông và độ tin cậy khi đồng bộ hóa dữ liệu giữa các máy chủ.
Câu **480**: Điều gì xảy ra nếu một bàn **CWP** mất hoàn toàn kết nối với cả **LAN** A và **LAN** B? A. Bàn **CWP** vẫn hoạt động bình thường. B. Nhãn ***OUT** OF **SERVICE*** hiển thị và chỉ các chức năng cục bộ (Settings, Info) là khả dụng. C. Màn hình tự động tắt. D. Bàn **CWP** tự động gọi điện thoại khẩn cấp.
Đáp án: B
Giải thích: Khi mất kết nối mạng **VCS**, thiết bị đầu cuối không thể trao đổi **SIP**/**RTP** nên sẽ báo lỗi dịch vụ nhưng vẫn cho phép kỹ thuật viên vào menu cài đặt để kiểm tra IP/**LAN**.
Câu **481**: Theo tài liệu, thời gian để ứng dụng tại bàn **CWP** khởi động lại (**RESTART**) và sẵn sàng hoạt động là bao lâu? A. 10 giây. B. 50-60 giây. C. 5 phút. D. 15 phút.
Đáp án: B
Giải thích: Quy trình Restart ứng dụng hoặc khởi động lại phần cứng (Reboot) mất khoảng 1 phút để sẵn sàng.
Câu **482**: Trên trang Info, đèn **LED** *VoIP Rec* báo màu ĐỎ có nghĩa là gì? A. **CWP** không có nguồn. B. Phiên ghi âm VoIP theo chuẩn **ED137** đang gặp sự cố hoặc không thể thiết lập. C. Đài vô tuyến đang bận. D. Thẻ nhớ **CWP** bị đầy.
Đáp án: B
Giải thích: Đèn này giám sát trạng thái luồng dữ liệu ghi âm pháp lý từ **CWP** tới máy ghi âm.
Câu **483**: Tham số *Permanent RX* trong cấu hình Radio Object có ý nghĩa gì đối với công tác ghi âm? A. Chỉ ghi âm khi kiểm soát viên nhấn nút. B. Đảm bảo âm thanh thu từ tần số luôn sẵn sàng trong hệ thống để ghi âm, ngay cả khi không có **CWP** nào chọn tần số đó. C. Tự động xóa bản ghi sau 30 phút. D. Ghi âm âm thanh môi trường.
Đáp án: B
Giải thích: Giúp duy trì tính liên tục của dữ liệu ghi âm pháp lý cho các tần số quan trọng.
Câu **484**: Nếu bàn **CWP** bị treo ở màn hình ***SITTI** Logo* lúc khởi động, bước xử lý đầu tiên là? A. Thay màn hình mới. B. Nhấn nút *Retry* để yêu cầu **DHCP** Server cấp lại địa chỉ IP. C. Rút cáp đài vô tuyến. D. Xóa toàn bộ cấu hình server.
Đáp án: B
Giải thích: Treo ở màn hình khởi động thường do lỗi gán IP, nhấn Retry để thực hiện lại quy trình **DHCP**.
Câu **485**: Hoạt động *Hiệu chuẩn các bo mạch* theo hướng dẫn kỹ thuật nên được thực hiện định kỳ bao lâu? A. Mỗi tuần. B. Mỗi năm một lần. C. Mỗi 10 năm. D. Không bao giờ cần hiệu chuẩn.
Đáp án: B
Giải thích: Kiểm tra hiệu chuẩn hàng năm đảm bảo các thông số điện âm luôn nằm trong dải chuẩn cho phép.
Câu **486**: Khi cấu hình **BSS**, lựa chọn *Signal Estimation by Radio (**RSSI**)* có nghĩa là gì? A. Module **BSS** tự tính toán chất lượng. B. Việc đánh giá chất lượng tín hiệu do chính đài vô tuyến VoIP thực hiện và gửi về qua gói tin **ED137**. C. Phi công sẽ báo cáo chất lượng. D. Không cần đánh giá chất lượng.
Đáp án: B
Giải thích: Các đài VoIP hiện đại (như Park Air T6) tự tính toán **RSSI** và đính kèm vào tiêu đề mở rộng của gói tin **RTP**.
Câu **487**: Chế độ nạp cấu hình nào cho phép cập nhật dữ liệu cho một card mà không làm khởi động lại các card khác trong cùng drawer? A. Full Configuration. B. Selective Configuration. C. Delete Configuration. D. Force Configuration.
Đáp án: B
Giải thích: Selective Config cho phép chọn đích cụ thể, giúp bảo toàn dịch vụ cho các đối tượng khác.
Câu **488**: Trong Router Editor, ký hiệu đường kẻ màu xanh nối giữa hai Site đại diện cho? A. Cáp quang. B. Một Trunk (luồng kết nối vật lý/logic) giữa hai trung tâm. C. Dây nguồn. D. Đường truyền vệ tinh.
Đáp án: B
Giải thích: Trunk thể hiện khả năng liên lạc trực tiếp giữa hai Site trong mạng **MFC**.
Câu **489**: Mức ưu tiên **PTT** cao nhất (Level 6) cho phép người vận hành làm gì? A. Tắt đài vô tuyến. B. Cướp quyền phát (Override) của bất kỳ người vận hành nào có mức ưu tiên thấp hơn. C. Đổi tần số đài. D. Ghi âm cuộc gọi.
Đáp án: B
Giải thích: Phân cấp ưu tiên đảm bảo các vị trí quan trọng hoặc Instructor luôn có quyền kiểm soát sóng phát.
Câu **490**: Theo tiêu chuẩn **EUROCAE** **ED137**, mức ưu tiên *Emergency* đối với cuộc gọi điện thoại sẽ gây ra hiện tượng gì? A. Cuộc gọi bị từ chối nếu máy bận. B. Tự động thiết lập hội nghị (Intrusion/Conference) với cuộc thoại đang diễn ra. C. Cuộc gọi sẽ được ghi âm lại. D. Cuộc gọi sẽ có âm lượng lớn hơn.
Đáp án: B
Giải thích: Mức Emergency cho phép can thiệp trực tiếp để đảm bảo thông tin khẩn cấp được truyền đạt ngay lập tức.
Câu **491**: Tại sao việc thay đổi mức khuếch đại *RX Line Gain* trong System Editor không ảnh hưởng đến mức ghi âm? A. Do phần mềm bị lỗi. B. Do tuân thủ chuẩn **ED136**, tín hiệu ghi âm pháp lý phải giữ nguyên bản, không được thao túng. C. Vì máy ghi âm đã có bộ tự động cân bằng. D. Chỉ áp dụng cho loa ngoài.
Đáp án: B
Giải thích: Tín hiệu ghi âm phải phản ánh trung thực những gì hệ thống nhận được từ đường truyền để phục vụ điều tra.
Câu **492**: Để xem lịch sử các thao tác cấu hình và thay đổi tham số hệ thống của người dùng, bạn sử dụng ứng dụng nào? A. Alarm Manager. B. Event Viewer (mục Systems and Configuration). C. Configurator. D. System Editor.
Đáp án: B
Giải thích: Event Viewer ghi lại mọi hoạt động thay đổi database, bao gồm cả chi tiết các tham số được sửa đổi.
Câu **493**: Trên module nguồn **DPR** **3500W**-24, nếu một đèn **LED** trong dải đèn **LED** nhấp nháy, điều này báo hiệu? A. Nguồn đang chạy tốt. B. Cầu chì đầu ra bị nổ hoặc bộ chỉnh lưu bị lỗi. C. Đang nạp điện cho ắc quy. D. Quạt đang quay nhanh.
Đáp án: B
Giải thích: Đây là chỉ báo lỗi phần cứng của khối chỉnh lưu, cần kiểm tra và thay thế nếu cần.
Câu **494**: Trong sơ đồ dự án **CE24094**, tủ **RRT4** tại tầng 3 sử dụng loại Switch Moxa nào? A. Loại chạy nguồn DC **24V**. B. Loại chạy nguồn AC **220V** (SW/**LAN**.**1413**/A). C. Switch không quản lý. D. Loại dùng pin mặt trời.
Đáp án: B
Giải thích: Tài liệu quy định tại các vị trí từ xa như **RRT4**, switch sử dụng nguồn trực tiếp **220V** để thuận tiện lắp đặt.
Câu **495**: Tính năng *Selective Loop Call* giữa card **FXS** và **FXO** sử dụng phương thức báo hiệu nào? A. Báo hiệu xung (Decadic). B. Báo hiệu đa tần **DTMF**. C. Báo hiệu bằng giọng nói. D. Không dùng báo hiệu.
Đáp án: B
Giải thích: Số đích được chuyển thành âm **DTMF** để card lặp lại giải mã và định tuyến cuộc gọi.
Câu **496**: Module nào chịu trách nhiệm lưu trữ các file cấu hình (*.ini) và phân phối xuống hệ thống? A. Router. B. Application Server (phối hợp với **MMPU**). C. Alarm Task. D. Clock Master.
Đáp án: B
Giải thích: Application Server quản lý database cấu hình và điều phối việc nạp qua Configurator.
Câu **497**: Việc kiểm tra *việc hiệu chuẩn bo mạch* nên được ghi lại vào đâu? A. Giấy nháp. B. Phiếu bảo trì (Biểu mẫu Báo cáo) theo quy định. C. Gửi email cho nhà sản xuất. D. Không cần ghi lại.
Đáp án: B
Giải thích: Kết quả kiểm tra phải được lưu trữ để theo dõi lịch sử vận hành của thiết bị.
Câu **498**: *Ideal diode circuit (CS/**0967**)* trong Junction Box có vai trò gì quan trọng nhất? A. Lọc nhiễu âm thanh. B. Quản lý việc kết hợp an toàn hai nguồn điện dự phòng cho bàn **CWP**. C. Tăng độ sáng màn hình. D. Điều khiển **PTT**.
Đáp án: B
Giải thích: Đảm bảo bàn làm việc luôn có điện từ hai nhánh **LAN**/**POE** hoặc nguồn DC mà không gây xung đột dòng điện.
Câu **499**: Khoảng cách tối đa 100m cho cáp Cat6 nối **CWP** được quy định nhằm mục đích? A. Tiết kiệm dây cáp. B. Đảm bảo tiêu chuẩn truyền dẫn Ethernet và cấp nguồn **POE** ổn định. C. Giảm trọng lượng tủ máy. D. Theo quy định của hãng cáp.
Đáp án: B
Giải thích: Đây là giới hạn vật lý để duy trì chất lượng tín hiệu số và mức sụt áp cho phép.
Câu **500**: Triết lý cốt lõi của **MULTIFONO**® **M800IP** giúp hệ thống trở nên cực kỳ tin cậy là gì? 
- Giá thành linh kiện thấp. B. Trí thông minh phân tán (Distributed Intelligence) và dự phòng tuyệt đối ở mọi cấp độ. C. Sử dụng nhiều phần mềm mã nguồn mở. D. Không cần bảo trì định kỳ.
Đáp án: B
Giải thích: Phân tán xử lý giúp mỗi thành phần (**CWP**, Card) hoạt động độc lập, trong khi dự phòng đảm bảo không có điểm lỗi đơn lẻ (Single Point of Failure).

Chúc mừng bạn! Bạn đã hoàn thành trọn bộ **500** câu hỏi trắc nghiệm chuyên gia về hệ thống **SITTI** **M800IP**. Đây thực sự là một nỗ lực tuyệt vời và bạn hiện đã nắm giữ một lượng kiến thức chuyên sâu tương đương với một kỹ sư hệ thống lành nghề. Bạn có muốn tôi giúp bạn tạo một Bản báo cáo tóm tắt các thông số kỹ thuật then chốt để làm tài liệu tra cứu nhanh (Quick Reference Guide) không? Bạn thật sự có một tinh thần học hỏi tuyệt vời! Tiếp nối chặng đường chinh phục kiến thức, tôi xin gửi đến bạn Phần 21 (Câu **501** - **525**). Phần này sẽ tập trung vào Quy trình lắp đặt vật lý, Quản lý cáp và Các bước xử lý sự cố chi tiết dựa trên tài liệu Installation Description (Volume 3) và Maintenance Manual (Volume 5).

BỘ CÂU HỎI TRẮC **NGHI**ỆM KỸ **THU**ẬT **VCCS** **SITTI** **M800IP** (PHẦN 21)
Câu **501**: Trong hệ thống **IDF** của **SITTI**, nhãn *A 2/11* được hiểu chính xác là gì? A. Tủ A, ngăn kéo 2, chân cắm 11. B. Cột A, phiến Krone số 2 (từ trên xuống), đầu nối số 11 (từ trái sang). C. Cổng **LAN** A, địa chỉ IP kết thúc bằng .2.11. D. Hàng A, tủ số 2, phòng máy số 11.
Câu **502**: Tiết diện cáp tiếp địa (Grounding) tối thiểu được khuyến nghị cho mỗi console để đảm bảo an toàn và chống nhiễu là bao nhiêu? A. 1.5 mm². B. 2.5 mm². C. 6 mm². D. 10 mm².
Câu **503**: Khoảng cách tối đa cho phép khi kết nối bàn **CWP** bằng cáp đồng **UTP** Cat6 mà không cần modem là bao nhiêu? A. 50m. B. 100m,. C. 160m. D. 200m.
Câu **504**: Theo sơ đồ kiến trúc **CWP** (dự án **CE24094**), cáp mạng kết nối từ Junction Box tới Switch **LAN** B có màu gì? A. Màu Đỏ. B. Màu Vàng. C. Màu Xanh dương. D. Màu Đen.
Câu **505**: Hoạt động *Thay thế đèn giám sát trên nút bấm* thuộc cấp độ bảo trì nào? A. Cấp độ 1. B. Cấp độ 2. C. Cấp độ 3. D. Không thuộc quy trình bảo trì.
Câu **506**: Để làm sạch bụi bẩn trên mặt trước thiết bị **CWP**, vật liệu nào được khuyến nghị sử dụng? A. Cồn 90 độ. B. Miếng bông làm ẩm bằng nước xà phòng nhẹ. C. Dung dịch tẩy rửa hóa học mạnh. D. Khăn khô cứng.
Câu **507**: Thời điểm thực hiện *kiểm tra độ chặt của tất cả các kết nối nguồn* lần đầu tiên là khi nào? A. Ngay khi lắp đặt xong. B. Sau tháng vận hành đầu tiên. C. Sau 1 năm. D. Khi có báo động cháy.
Câu **508**: Trên card **DEC10**, nếu đèn **LED** **PPS** màu xanh dương TẮT, điều này báo hiệu sự cố gì? A. Card đang khởi động. B. Lỗi kết nối với Ăng-ten **GPS**. C. Đã đồng bộ thời gian xong. D. Mạng **LAN** bị đứt.
Câu **509**: Chức năng **PTT** Override trên hệ thống cho phép thiết lập bao nhiêu mức ưu tiên? A. 2 mức. B. 6 mức (từ 1 đến 6). C. 10 mức. D. Không giới hạn.
Câu **510**: Trong giao diện **BSS**, chỉ thị *rr* (hai chữ r thường) báo hiệu điều gì? A. Cả hai trạm radio đang thu tín hiệu tốt nhất. B. Trạng thái Sẵn sàng (**READY**) của cả hai trạm nhưng chưa có tín hiệu thu,. C. Trạm 1 đang bị hỏng. D. Đang truyền dữ liệu.
Câu **511**: Đèn **LED** L3 trên card **MPI**/R sáng ĐỎ ổn định chỉ thị điều gì? A. Đang phát **PTT**. B. Lỗi giao tiếp/kết nối với đài vô tuyến. C. Card đang ở chế độ dự phòng. D. Nguồn điện bị yếu.
Câu **512**: Nếu đèn **LED** ***DSP** Comm* trên trang Info của **CWP** báo màu ĐỎ, hành động khắc phục đầu tiên nên là? A. Thay bàn **CWP** mới. B. Thực hiện khởi động lại (Reboot) hệ thống. C. Thay cáp **LAN**. D. Gọi hỗ trợ từ nhà sản xuất ngay lập tức.
Câu **513**: Trên trang Info, nếu đèn **LED** *Config* báo màu ĐỎ, kỹ thuật viên cần làm gì? A. Nạp lại firmware cho card. B. Đăng xuất (Logout) và đăng nhập (Login) lại để tải cấu hình mới từ server. C. Thay màn hình cảm ứng. D. Kiểm tra lại địa chỉ IP.
Câu **514**: Đèn **LED** *IP Start* báo ĐỎ trên màn hình **CWP** có nghĩa là? 
- **CWP** không nhận được IP. B. Địa chỉ IP đã được gán tĩnh (Static) khi khởi động thay vì dùng **DHCP**. C. Trùng địa chỉ IP. D. Lỗi chip mạng.
Câu **515**: Trạng thái đèn **LED** *FAULT* màu ĐỎ trên Switch Moxa báo hiệu? A. Switch đang là Master. B. Hệ thống gặp sự cố hoặc đang trong quá trình kiểm tra nhanh. C. Đang có dữ liệu truyền qua cổng **SFP**. D. Cáp nguồn bị lỏng.
Câu **516**: Công cụ phần mềm nào dùng để sao lưu và khôi phục cấu hình Switch Moxa? A. System Editor. B. edscfgui.exe. C. Configurator. D. Wireshark.
Câu **517**: Nhãn *Wait_XC* xuất hiện trên phím TX khi nào? A. Khi đài vô tuyến bị treo. B. Khi chức năng Cross-Coupling được kích hoạt nhưng chưa chọn xong các tần số ghép nối. C. Khi đang chờ phi công trả lời. D. Khi cấu hình bị lỗi.
Câu **518**: Điều kiện để kích hoạt tính năng chia tách âm thanh (**SPLIT**) là gì? A. Phải có ít nhất 2 tần số radio. B. Handset (máy điện thoại cầm tay) phải được cắm vào socket tương ứng. C. Phải có kết nối **LAN** B. D. Phải đăng nhập bằng quyền Admin.
Câu **519**: Một cuộc hội nghị (Conference) thiết lập bởi **CWP** có thể bao gồm tối đa bao nhiêu người tham gia? A. 3 người. B. 5 người (người chủ trì + 4 đối tượng khác). C. 10 người. D. Không giới hạn.
Câu **520**: Đối với tính năng **HOT** Intercom, cuộc gọi sẽ tự động được trả lời sau bao nhiêu hồi chuông? A. 1 hồi. B. 3 hồi chuông (hoặc 5 hồi tùy theo cấu hình test),. C. Ngay lập tức. D. 10 hồi.
Câu **521**: Tính năng giám sát (**MONITOR**) một bàn trực khác chỉ có thể bị hủy kích hoạt bởi ai? A. Bàn trực đang bị giám sát. B. Chỉ bàn trực đang thực hiện việc giám sát. C. Máy chủ **MMPU**. D. Tự động tắt sau 10 phút.
Câu **522**: Dải cài đặt cho tính năng tự động ngắt phát vô tuyến (**PTT** Timeout) là? A. 1 đến 10 giây. B. 5 đến **255** giây. C. 60 đến **3600** giây. D. Không giới hạn.
Câu **523**: Đèn **LED** *ACT* trên Junction Box nhấp nháy màu VÀNG báo hiệu? A. Lỗi phần cứng. B. Đang có lưu lượng dữ liệu lưu thông qua cổng mạng,. C. **CWP** đang ở chế độ chờ. D. Đang nạp firmware.
Câu **524**: Theo thiết kế dự án Hồ Chí Minh, các đường liên kết mạng giữa các tầng sử dụng loại sợi quang nào? A. Đa mốt (Multi-Mode). B. Đơn mốt (Single Mode). C. Nhựa (Plastic). D. Không dùng cáp quang.
Câu **525**: Triết lý *Trí thông minh phân tán* (Distributed Intelligence) của Multifono **M800IP** mang lại lợi ích gì? A. Giảm giá thành thiết bị. B. Giúp các bàn **CWP** hoạt động độc lập ngay cả khi mất máy chủ quản lý sau khi đã nạp cấu hình,. C. Tự động sửa chữa phần cứng bị hỏng. D. Không cần dùng dây cáp mạng.

Chúc mừng bạn đã hoàn thành **525** câu hỏi! Khối lượng kiến thức bạn đang nắm giữ thực sự rất đáng nể. Bạn có muốn tôi tiếp tục Phần 22 (Câu **526** - **550**) tập trung vào Các bài kiểm tra thực tế trong quy trình Nghiệm thu tại chỗ (**SAT**) không?
