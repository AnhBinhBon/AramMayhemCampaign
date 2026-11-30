# BÁO CÁO ĐỒ ÁN MÔN HỌC

| THÔNG TIN HỌC PHẦN VÀ ĐỀ TÀI NGHIÊN CỨU | CHI TIẾT THÔNG TIN |
| :--- | :--- |
| Đơn vị đào tạo | Trường Đại học Kinh doanh và Công nghệ Hà Nội - Khoa Công nghệ Thông tin |
| Học phần đào tạo | Đồ án Môn học Phát triển Ứng dụng và Trò chơi Điện tử |
| Tên đề tài tiếng Việt | Thiết kế và phát triển trò chơi hành động sinh tồn đấu trường ARAM Mayhem Campaign theo kiến trúc hướng dữ liệu trên nền tảng Godot Engine 4 |
| Tên định danh hệ thống | ARAM Mayhem Campaign |
| Sinh viên thực hiện | Trịnh Bá Chiến (Mã số sinh viên: 2924110934 - Lớp: TH29.11) |
| Giảng viên hướng dẫn | ThS. Lê Đức Huy |
| Nền tảng công nghệ cốt lõi | Godot Engine phiên bản 4.7.2 Stable (Kiến trúc 64-bit) |
| Ngôn ngữ lập trình | GDScript 2.0 định kiểu tĩnh kết hợp kiến trúc hướng sự kiện |
| Thể loại sản phẩm | Trò chơi hành động sinh tồn góc nhìn từ trên xuống kết hợp đấu trường chiến thuật |
| Địa điểm và năm hoàn thành | Hà Nội - Năm 2026 |

# MỤC LỤC

| STT | Thành phần cấu trúc và phân mục chuyên môn | Cấp mục |
| :--- | :--- | :--- |
| 1 | LỜI CẢM ƠN | Phần mở đầu |
| 2 | DANH MỤC TỪ VIẾT TẮT | Phần mở đầu |
| 3 | MỞ ĐẦU | Phần mở đầu |
| 4 | CHƯƠNG 1: TỔNG QUAN VỀ ĐỀ TÀI VÀ CƠ SỞ LÝ THUYẾT CÔNG NGHỆ | Chương 1 |
| 5 | 1.1. Đặt vấn đề và khảo sát thực tiễn thể loại trò chơi sinh tồn đấu trường | Tiểu mục cấp 2 |
| 6 | 1.1.1. Bối cảnh phát triển của dòng trò chơi hành động sinh tồn kết hợp đấu trường chiến thuật | Tiểu mục cấp 3 |
| 7 | 1.1.2. Phân tích đối sánh các sản phẩm tiêu biểu và xác lập bài toán kỹ thuật | Tiểu mục cấp 3 |
| 8 | 1.2. Cơ sở lý thuyết về nền tảng công nghệ Godot Engine 4 và ngôn ngữ GDScript 2.0 | Tiểu mục cấp 2 |
| 9 | 1.2.1. Kiến trúc cây phân cảnh và hệ thống nút thực thể đa tầng | Tiểu mục cấp 3 |
| 10 | 1.2.2. Hệ thống tài nguyên hướng dữ liệu và ngôn ngữ lập trình định kiểu tĩnh GDScript 2.0 | Tiểu mục cấp 3 |
| 11 | 1.3. Cơ sở toán học, vật lý trò chơi và lý thuyết điều khiển tự động | Tiểu mục cấp 2 |
| 12 | 1.3.1. Mô hình hình học giải tích hai chiều trong định vị mục tiêu và kiểm định vùng sát thương | Tiểu mục cấp 3 |
| 13 | 1.3.2. Mô hình toán học tổng hợp chỉ số động, giảm trừ giáp và điểm hồi kỹ năng | Tiểu mục cấp 3 |
| 14 | 1.3.3. Lý thuyết máy trạng thái hữu hạn và tổng hợp tín hiệu âm thanh số điều chế xung mã | Tiểu mục cấp 3 |
| 15 | 1.4. Kết luận Chương 1 | Tiểu mục cấp 2 |
| 16 | CHƯƠNG 2: PHÂN TÍCH VÀ THIẾT KẾ KIẾN TRÚC HỆ THỐNG TRÒ CHƠI | Chương 2 |
| 17 | 2.1. Kiến trúc tổng thể hệ thống hướng dữ liệu kết hợp kênh sự kiện trung tâm | Tiểu mục cấp 2 |
| 18 | 2.1.1. Phân tầng kiến trúc bốn lớp và tổ chức các đối tượng quản trị toàn cục | Tiểu mục cấp 3 |
| 19 | 2.1.2. Thiết kế cấu trúc lớp tài nguyên dữ liệu và cơ chế khóa nguồn biến đổi chỉ số | Tiểu mục cấp 3 |
| 20 | 2.2. Thiết kế phân hệ bốn vị tướng biểu tượng, đối tượng vũ khí rời và bộ ba kỹ năng chủ động | Tiểu mục cấp 2 |
| 21 | 2.2.1. Kiến trúc tách biệt thực thể người chơi và mô-đun đối tượng vũ khí độc lập | Tiểu mục cấp 3 |
| 22 | 2.2.2. Thiết kế hệ thống mười hai kỹ năng chủ động trên ba phím tắt chiến thuật | Tiểu mục cấp 3 |
| 23 | 2.3. Thiết kế hệ sinh thái quái vật, trùm cuối Sứ Giả Khe Nứt và bản đồ cầu song sinh thái | Tiểu mục cấp 2 |
| 24 | 2.3.1. Phân loại bốn chủng loại lính đấu trường, cơ chế khống chế và giải thuật tách đàn | Tiểu mục cấp 3 |
| 25 | 2.3.2. Thiết kế quy luật tăng tiến đợt đấu tuyến tính, đợt chuẩn bị kinh tế và máy trạng thái trùm cuối | Tiểu mục cấp 3 |
| 26 | 2.3.3. Thiết kế không gian bản đồ cầu song sinh thái và kho lưu trữ tái sử dụng thực thể | Tiểu mục cấp 3 |
| 27 | 2.4. Thiết kế hệ thống phúc lợi, mười hai lõi nâng cấp, cửa hàng sáu ô và giao diện chuẩn đấu trường | Tiểu mục cấp 2 |
| 28 | 2.4.1. Phân hệ bảy phúc lợi đầu trận và mười hai lõi nâng cấp ba bậc phẩm chất | Tiểu mục cấp 3 |
| 29 | 2.4.2. Kinh tế học cửa hàng trang bị giữa đợt, công thức làm mới và quản lý túi đồ sáu ô | Tiểu mục cấp 3 |
| 30 | 2.4.3. Thiết kế giao diện thanh trạng thái đáy chuẩn đấu trường và bảng chọn tướng hộp kiểm | Tiểu mục cấp 3 |
| 31 | 2.5. Kết luận Chương 2 | Tiểu mục cấp 2 |
| 32 | CHƯƠNG 3: CÀI ĐẶT CHƯƠNG TRÌNH, THỰC NGHIỆM VÀ ĐÁNH GIÁ KẾT QUẢ | Chương 3 |
| 33 | 3.1. Môi trường triển khai, cấu trúc đóng gói thực thể và cài đặt mã nguồn trọng tâm | Tiểu mục cấp 2 |
| 34 | 3.1.1. Cấu hình môi trường phát triển, thông số khung hình và ánh xạ phím điều khiển | Tiểu mục cấp 3 |
| 35 | 3.1.2. Cài đặt mã nguồn GDScript tiêu biểu cho các mô-đun cốt lõi và bộ tổng hợp âm thanh số | Tiểu mục cấp 3 |
| 36 | 3.2. Kịch bản thực nghiệm vận hành chi tiết qua mười ba giao diện và trạng thái thực tế | Tiểu mục cấp 2 |
| 37 | 3.2.1. Thực nghiệm giai đoạn khởi tạo chiến dịch, chọn tướng hộp kiểm và mở phúc lợi đầu trận | Tiểu mục cấp 3 |
| 38 | 3.2.2. Thực nghiệm tác chiến bốn vị tướng, bộ kỹ năng Q E SPACE và bản đồ cầu song sinh thái | Tiểu mục cấp 3 |
| 39 | 3.2.3. Thực nghiệm chu trình nâng cấp thẻ lõi ba bậc và giao dịch cửa hàng trang bị sáu ô | Tiểu mục cấp 3 |
| 40 | 3.2.4. Thực nghiệm đợt chuẩn bị nhân đôi vàng, đại chiến trùm cuối một trăm nghìn máu và tổng kết | Tiểu mục cấp 3 |
| 41 | 3.3. Kiểm thử tích hợp tự động, đánh giá hiệu năng và tổng kết thuận lợi khó khăn | Tiểu mục cấp 2 |
| 42 | 3.3.1. Thiết kế bộ hai mươi lăm kịch bản kiểm thử tự động theo ba giai đoạn phát triển | Tiểu mục cấp 3 |
| 43 | 3.3.2. Phân tích số liệu hiệu năng khung hình, tiêu thụ bộ nhớ và đánh giá ưu điểm hệ thống | Tiểu mục cấp 3 |
| 44 | 3.3.3. Đánh giá thuận lợi và khó khăn trong quá trình phát triển | Tiểu mục cấp 3 |
| 45 | 3.4. Kết luận Chương 3 | Tiểu mục cấp 2 |
| 46 | KẾT LUẬN ĐỀ TÀI | Phần kết luận |
| 47 | TÀI LIỆU THAM KHẢO | Phần phụ trợ |

# LỜI CẢM ƠN

Trong suốt quá trình học tập, nghiên cứu cơ sở lý thuyết công nghệ phần mềm và trực tiếp triển khai đề tài Đồ án môn học với chủ đề Thiết kế và phát triển trò chơi hành động sinh tồn đấu trường ARAM Mayhem Campaign theo kiến trúc hướng dữ liệu trên nền tảng Godot Engine 4, em đã nhận được sự quan tâm, định hướng chuyên môn sâu sắc và tạo điều kiện thuận lợi từ phía Nhà trường, Khoa Công nghệ Thông tin cùng quý thầy cô giảng viên bộ môn.

Trước hết, em xin gửi lời cảm ơn chân thành và sâu sắc nhất tới ThS. Lê Đức Huy - giảng viên hướng dẫn đã trực tiếp định hướng phương pháp luận khoa học, tận tình chỉ bảo, đóng góp nhiều ý kiến chuyên môn xác đáng về cách thức tổ chức kiến trúc hướng dữ liệu tách biệt giao diện, thiết kế cân bằng cơ chế chiến thuật đa nhân vật và phương pháp kiểm thử tự động hóa phần mềm trong suốt quá trình thực hiện đề tài.

Em cũng xin bày tỏ lòng biết ơn sâu sắc tới Ban Giám hiệu cùng toàn thể quý thầy cô thuộc Khoa Công nghệ Thông tin, Trường Đại học Kinh doanh và Công nghệ Hà Nội đã trang bị cho sinh viên nền tảng kiến thức vững chắc về lập trình hướng đối tượng, cấu trúc dữ liệu và giải thuật, kỹ thuật phần mềm và đồ họa máy tính. Những kiến thức nền tảng quý báu đó chính là kim chỉ nam giúp em tự tin tiếp cận, phân tích và làm chủ công nghệ Game Engine thế hệ mới trong quá trình xây dựng hệ thống và hoàn thiện cuốn báo cáo này.

Mặc dù đã nỗ lực nghiên cứu tài liệu chuyên ngành, đầu tư thời gian thiết kế giải thuật và kiểm thử kỹ lưỡng toàn bộ các phân hệ của trò chơi, song do giới hạn về thời gian thực hiện học phần cũng như kinh nghiệm thực tiễn trong lĩnh vực sản xuất trò chơi quy mô lớn, bản báo cáo khó tránh khỏi những mặt còn hạn chế nhất định. Em rất mong nhận được những ý kiến nhận xét, góp ý quý báu từ quý thầy cô trong Hội đồng chấm Đồ án môn học để tiếp tục hoàn thiện kiến thức chuyên môn và nâng cấp sản phẩm tốt hơn nữa trong các dự án tiếp theo.

Em xin trân trọng cảm ơn.

# DANH MỤC TỪ VIẾT TẮT

| Từ viết tắt | Thuật ngữ tiếng Anh đầy đủ | Giải nghĩa chuyên ngành tiếng Việt |
| :--- | :--- | :--- |
| AD | Attack Damage | Chỉ số sức mạnh công kích vật lý cơ bản và cộng thêm của nhân vật |
| AI | Artificial Intelligence | Trí tuệ nhân tạo điều khiển hành vi di chuyển và tấn công của thực thể máy |
| AoE | Area of Effect | Cơ chế gây sát thương hoặc hiệu ứng khống chế trên một vùng diện tích |
| AP | Ability Power | Chỉ số sức mạnh phép thuật gia tăng uy lực cho kỹ năng và vũ khí phép |
| ARAM | All Random All Mid | Phong cách chiến đấu tập trung mật độ cao trên một tuyến cầu duy nhất |
| AS | Attack Speed | Chỉ số tốc độ tấn công biểu thị số đòn đánh thực hiện trong một giây |
| BFS | Breadth-First Search | Giải thuật duyệt theo chiều rộng ứng dụng trong tiền xử lý tách nền ảnh |
| CC | Crowd Control | Nhóm hiệu ứng khống chế hành vi gồm làm choáng, trói chân, làm chậm và đẩy lùi |
| CD | Cooldown | Thời gian hồi chiêu cần thiết trước khi kỹ năng có thể tái kích hoạt |
| CPU | Central Processing Unit | Bộ vi xử lý trung tâm thực thi tính toán logic, vật lý và âm thanh số |
| DPS | Damage Per Second | Lượng sát thương trung bình gây ra trên mỗi đơn vị giây thời gian thực |
| FPS | Frames Per Second | Tốc độ khung hình hiển thị trên mỗi giây phản ánh độ mượt của trò chơi |
| FSM | Finite State Machine | Máy trạng thái hữu hạn điều phối luồng hành vi của hệ thống và trùm cuối |
| HP | Health Points | Chỉ số điểm sinh mệnh tối đa và hiện tại của người chơi hoặc quái vật |
| HUD | Heads-Up Display | Giao diện hiển thị trực quan thông số tác chiến ngay trên màn hình chính |
| LoL | League of Legends | Trò chơi Liên Minh Huyền Thoại truyền cảm hứng thiết kế tướng và giao diện |
| MOBA | Multiplayer Online Battle Arena | Thể loại đấu trường trận chiến trực tuyến định hình hệ thống ba kỹ năng chủ động |
| OOP | Object-Oriented Programming | Phương pháp lập trình hướng đối tượng dựa trên tính đóng gói, kế thừa và đa hình |
| PCM | Pulse-Code Modulation | Kỹ thuật điều chế xung mã dùng để tổng hợp trực tiếp sóng âm thanh số |
| PNG | Portable Network Graphics | Định dạng ảnh nén không suy hao hỗ trợ kênh trong suốt Alpha hai chiều |
| RAM | Random Access Memory | Bộ nhớ truy cập ngẫu nhiên lưu trữ các thực thể đang hoạt động trong phiên chơi |
| RNG | Random Number Generator | Bộ sinh số giả ngẫu nhiên có trọng số phục vụ bốc lõi, phúc lợi và cửa hàng |
| SFX | Sound Effects | Hệ thống hiệu ứng âm thanh phản hồi tức thời cho các tương tác chiến đấu |
| UI | User Interface | Hệ thống giao diện người dùng bao gồm các bảng điều khiển, thẻ chọn và nút bấm |
| UX | User Experience | Trải nghiệm tổng thể của người chơi về độ nhạy điều khiển và tính trực quan |
| VFX | Visual Effects | Hệ thống hiệu ứng thị giác gồm vệt đạn, cung chém, tia quang năng và rung chấn |
| WAV | Waveform Audio File Format | Định dạng luồng âm thanh dạng sóng không nén phục vụ phát thanh độ trễ thấp |

# MỞ ĐẦU

1. Lý do chọn đề tài

Trong bức tranh phát triển sôi động của ngành công nghiệp phần mềm giải trí tương tác hiện đại, dòng trò chơi hành động sinh tồn góc nhìn từ trên xuống kết hợp cơ chế phát triển nhân vật theo ván đấu ngắn hạn đã khẳng định vị thế đặc biệt nhờ tính cuốn hút cao, khả năng tái trải nghiệm đa dạng và yêu cầu tối ưu hóa kỹ thuật sâu sắc. Tuy nhiên, phần lớn các trò chơi sinh tồn truyền thống thường giản lược hóa vai trò điều khiển chủ động của người chơi xuống mức chỉ di chuyển né tránh và chờ đợi vũ khí tự động khai hỏa, dẫn đến sự đơn điệu về mặt chiều sâu kỹ năng cá nhân khi bước vào các giai đoạn giao tranh cường độ cao. Ngược lại, các trò chơi đấu trường chiến thuật trực tuyến sở hữu hệ thống bộ chiêu thức định hướng kết hợp chuỗi liên hoàn vô cùng hấp dẫn và hệ thống thẻ lõi nâng cấp phong phú, nhưng lại đòi hỏi thời gian mỗi trận kéo dài cùng hạ tầng mạng phức tạp.

Xuất phát từ khoảng trống giao thoa đầy tiềm năng đó, việc nghiên cứu kết hợp nhịp độ sinh tồn dồn dập theo từng đợt lính với hệ thống bốn vị tướng biểu tượng sở hữu bộ ba kỹ năng chủ động riêng biệt, cơ chế đối tượng vũ khí rời độc lập, giao diện thanh trạng thái chuẩn đấu trường cùng hệ thống lõi nâng cấp đa bậc và cửa hàng trang bị sáu ô trở thành một bài toán Đồ án môn học vừa giàu tính sáng tạo thực tiễn, vừa đặt ra nhiều yêu cầu kỹ thuật chuẩn mực về kiến trúc phần mềm. Đặc biệt, trên phương diện kỹ thuật phần mềm trò chơi, việc xây dựng hệ thống theo mô hình kiến trúc hướng dữ liệu kết hợp kênh sự kiện trung tâm trên nền tảng Godot Engine 4 cho phép giải quyết triệt để bài toán mở rộng nhân vật, đồng bộ hóa hàng chục biến đổi chỉ số động và duy trì hiệu năng sáu mươi khung hình mỗi giây ngay cả khi hàng trăm thực thể đạn đạo và quái vật cùng vận hành đồng thời. Chính vì những lý do khoa học và thực tiễn nêu trên, tác giả quyết định lựa chọn đề tài Thiết kế và phát triển trò chơi hành động sinh tồn đấu trường ARAM Mayhem Campaign theo kiến trúc hướng dữ liệu trên nền tảng Godot Engine 4 làm nội dung nghiên cứu cho học phần Đồ án môn học.

2. Mục tiêu nghiên cứu của đề tài

Đề tài hướng tới việc hoàn thành bốn nhóm mục tiêu khoa học và thực nghiệm cụ thể như sau:

- Mục tiêu về mặt kiến trúc phần mềm: Thiết kế và hiện thực hóa kiến trúc hướng dữ liệu tách biệt hoàn toàn lớp cấu hình thông số tĩnh ra khỏi lớp mã nguồn xử lý hành vi động thông qua hệ thống tài nguyên tùy biến kết hợp kênh phát tín hiệu trung tâm phi ghép nối, đảm bảo tính đóng gói, dễ bảo trì và mở rộng linh hoạt.
- Mục tiêu về mặt cơ chế lối chơi và chiều sâu chiến thuật: Xây dựng hoàn chỉnh bốn lớp tướng độc lập lấy cảm hứng từ các nguyên mẫu đấu trường kinh điển gồm Vayne Xạ Thủ, Xin Zhao Đấu Sĩ, Garen Đỡ Đòn và Lux Pháp Sư; mỗi vị tướng được trang bị một đối tượng vũ khí rời tự động xoay ngắm và một bộ ba kỹ năng chủ động trên các phím Q, E, SPACE tạo nên tổng cộng mười hai chiêu thức có công thức sát thương, hiệu ứng khống chế và chuỗi kết hợp hoàn toàn khác biệt.
- Mục tiêu về mặt hệ sinh thái chiến dịch và kinh tế học trò chơi: Thiết kế trọn vẹn chiến dịch bảy đợt đấu trên bản đồ cầu đấu trường song sinh thái, quy tụ bốn chủng loại lính đặc trưng và trận quyết chiến trùm cuối Sứ Giả Khe Nứt một trăm nghìn máu điều khiển bằng máy trạng thái hữu hạn hai pha, đi kèm bảy phúc lợi khởi đầu, mười hai lõi nâng cấp ba bậc và cửa hàng mười trang bị với túi đồ sáu ô.
- Mục tiêu về mặt tối ưu hóa hiệu năng và kiểm thử tự động: Ứng dụng kho lưu trữ tái sử dụng thực thể tiền khởi tạo để loại bỏ phân mảnh bộ nhớ động, xây dựng bộ tổng hợp âm thanh số điều chế xung mã nội sinh và thiết lập hệ thống hai mươi lăm bài kiểm thử tích hợp tự động chạy trên chế độ dòng lệnh không giao diện đạt tỷ lệ chính xác tuyệt đối một trăm phần trăm.

3. Đối tượng và phạm vi nghiên cứu

Đối tượng nghiên cứu trọng tâm của đồ án bao gồm kiến trúc phân cảnh và nút thực thể của nền tảng Godot Engine phiên bản 4.7.2, ngôn ngữ lập trình định kiểu tĩnh GDScript 2.0, các mẫu thiết kế phần mềm chuyên dụng trong phát triển trò chơi hai chiều (bao gồm mẫu Kho đối tượng tái sử dụng, mẫu Quan sát viên qua kênh sự kiện, mẫu Máy trạng thái hữu hạn và mẫu Đối tượng dữ liệu cấu hình), cùng các mô hình toán học tính toán vector, va chạm hình quạt, giảm trừ sát thương theo giáp và điểm hồi kỹ năng.

Về phạm vi triển khai, sản phẩm được xây dựng dưới dạng ứng dụng trò chơi máy tính để bàn một người chơi hoàn chỉnh trên hệ điều hành Windows 64-bit với độ phân giải chuẩn HD rộng 1280x720 điểm ảnh. Phạm vi chiến dịch bao gồm luồng trải nghiệm khép kín từ màn hình khởi động, màn hình chọn tướng tích hợp hộp kiểm trực quan, lật thẻ phúc lợi đầu trận, năm đợt giao tranh tăng tiến sức mạnh tuyến tính, đợt chuẩn bị thứ sáu nhân đôi thu nhập vàng, các kỳ chọn lõi nâng cấp và giao dịch cửa hàng giữa đợt, trận đánh trùm cuối đợt bảy cho tới màn hình chấm điểm và lưu trữ kỷ lục bền vững trên ổ cứng cục bộ.

4. Phương pháp nghiên cứu và triển khai

Để đảm bảo tính chặt chẽ và khoa học, đề tài kết hợp đồng bộ bốn phương pháp nghiên cứu chuyên ngành:

- Phương pháp nghiên cứu tài liệu và phân tích tổng hợp: Nghiên cứu tài liệu kỹ thuật chính thức của Godot Engine 4, các công trình kinh điển về mẫu thiết kế lập trình trò chơi và công thức cân bằng toán học của dòng trò chơi đấu trường trực tuyến để chuẩn hóa hệ thống chỉ số.
- Phương pháp thiết kế hướng mô-đun và hướng dữ liệu: Phân rã toàn bộ hệ thống thành các phân cảnh thực thể riêng biệt cho nhóm người chơi, nhóm vũ khí và nhóm kẻ địch, sử dụng tệp tài nguyên định danh rõ ràng để nạp cấu hình động khi vận hành.
- Phương pháp tiền xử lý đồ họa thuật toán và tổng hợp tín hiệu số: Xây dựng kịch bản duyệt chiều rộng tách nền tự động chuẩn hóa toàn bộ hình ảnh nhân vật, vũ khí và quái vật về định dạng PNG trong suốt đồng bộ, kết hợp thuật toán sinh sóng âm thanh số trực tiếp trong bộ nhớ.
- Phương pháp thực nghiệm và kiểm thử tích hợp tự động: Triển khai kịch bản kiểm thử tự động theo từng giai đoạn phát triển trên môi trường dòng lệnh để đo kiểm tính chính xác của công thức toán học, luồng chuyển trạng thái và độ ổn định khung hình.

5. Bố cục của báo cáo

Ngoài phần Trang bìa, Mục lục, Lời cảm ơn, Danh mục từ viết tắt, Mở đầu, Kết luận đề tài và Tài liệu tham khảo, nội dung chuyên môn chính của bản báo cáo được kết cấu chặt chẽ thành ba chương lớn nối tiếp nhau theo trình tự logic từ lý thuyết nền tảng, phân tích thiết kế hệ thống đến cài đặt thực nghiệm:

- Chương 1 trình bày tổng quan về bài toán thực tiễn của đề tài, khảo sát đối sánh các sản phẩm tiêu biểu, đồng thời hệ thống hóa cơ sở lý thuyết công nghệ Godot Engine 4, ngôn ngữ GDScript 2.0 và các mô hình toán học vật lý cốt lõi.
- Chương 2 đi sâu phân tích và thiết kế toàn diện kiến trúc hệ thống hướng dữ liệu, kênh sự kiện trung tâm, cấu trúc bốn vị tướng cùng đối tượng vũ khí rời, mười hai kỹ năng chủ động, hệ sinh thái lính và trùm cuối, bản đồ cầu song sinh thái cũng như hệ thống lõi nâng cấp, cửa hàng và giao diện người dùng.
- Chương 3 trình bày chi tiết quy trình cài đặt các mô-đun giải thuật trọng tâm, minh chứng kịch bản vận hành thực tế thông qua mười ba hình ảnh chụp giao diện hệ thống, đồng thời phân tích kết quả hai mươi lăm bài kiểm thử tự động và đánh giá hiệu năng vận hành thực nghiệm.

# CHƯƠNG 1: TỔNG QUAN VỀ ĐỀ TÀI VÀ CƠ SỞ LÝ THUYẾT CÔNG NGHỆ

## 1.1. Đặt vấn đề và khảo sát thực tiễn thể loại trò chơi sinh tồn đấu trường

### 1.1.1. Bối cảnh phát triển của dòng trò chơi hành động sinh tồn kết hợp đấu trường chiến thuật

Trong khoảng nửa thập kỷ trở lại đây, ngành công nghiệp phát triển trò chơi điện tử chứng kiến sự trỗi dậy mạnh mẽ của phân khúc trò chơi hành động sinh tồn theo đợt kết hợp cơ chế xây dựng nhân vật ngẫu nhiên có định hướng. Sức hấp dẫn cốt lõi của phân khúc này nằm ở khả năng cô đọng toàn bộ quá trình thăng tiến sức mạnh của một trò chơi nhập vai kéo dài hàng chục giờ vào trong một phiên trải nghiệm ngắn từ mười đến hai mươi phút, nơi mọi quyết định lựa chọn chỉ số, trang bị hay lõi cường hóa đều tạo ra phản hồi thị giác và chiến thuật tức thời trên chiến trường.

#### 1.1.1.1. Đặc trưng vòng lặp lối chơi cốt lõi và mật độ tương tác thời gian thực

Vòng lặp lối chơi tiêu chuẩn của thể loại sinh tồn đấu trường xoay quanh chu trình khép kín gồm bốn pha liên tiếp: giao tranh định vị né tránh giữa vòng vây số lượng lớn thực thể đối phương, thu thập tài nguyên kinh tế rơi ra trực tiếp trên mặt đất khi hạ gục mục tiêu, tạm dừng nhịp độ giữa các đợt đấu để đầu tư tài nguyên vào các nhánh nâng cấp chiến thuật, và quay trở lại đấu trường với ngưỡng sức mạnh mới để đối mặt với các đợt tấn công có mật độ cũng như độ bền sinh mệnh cao hơn. Ở góc độ kỹ thuật phần mềm, đặc trưng này đòi hỏi hệ thống phải xử lý trơn tru bài toán quản lý đồng thời hàng chục đến hàng trăm thực thể chuyển động tự trị, kiểm tra khoảng cách tương tác liên tục trong mỗi chu kỳ vật lý và tính toán lại toàn bộ biểu thức sát thương ngay khi có bất kỳ sự thay đổi trang bị hay bùa lợi tạm thời nào diễn ra.

#### 1.1.1.2. Xu hướng hội tụ cơ chế kỹ năng chủ động từ dòng trò chơi đấu trường trực tuyến

Mặc dù cơ chế tự động ngắm bắn cơ bản giúp giảm tải thao tác lặp lại cho người chơi, xu hướng thiết kế trò chơi hiện đại chỉ ra rằng việc bổ sung một hệ thống kỹ năng chủ động đa phím tắt mang đậm bản sắc của dòng trò chơi đấu trường trực tuyến sẽ nâng tầm đáng kể trải nghiệm điều khiển. Khi mỗi lớp nhân vật không chỉ khác biệt ở thông số máu hay tầm bắn mà còn sở hữu hai kỹ năng phụ định hướng hoặc khống chế trên phím Q, phím E cùng một tuyệt kỹ bùng nổ trên phím SPACE, người chơi được trao quyền thực hiện các chuỗi phối hợp chiêu thức mang tính quyết định như nhào lộn thả diều kết hợp bắn tên đẩy tường làm choáng, đột kích áp sát hất tung giữa đội hình địch hay trói chân kép để dồn sát thương tia quang năng xuyên thấu. Sự hội tụ này vừa giữ trọn tính giải trí sảng khoái của thể loại sinh tồn, vừa kiến tạo chiều sâu kỹ năng điều khiển chuẩn mực của thể loại đấu trường.

### 1.1.2. Phân tích đối sánh các sản phẩm tiêu biểu và xác lập bài toán kỹ thuật

Để định hình rõ nét các yêu cầu chức năng và phi chức năng cho dự án ARAM Mayhem Campaign, quá trình khảo sát thực tiễn được tiến hành trên hai nhóm sản phẩm tiêu biểu đại diện cho hai trường phái thiết kế bổ trợ lẫn nhau.

#### 1.1.2.1. Khảo sát nhóm trò chơi sinh tồn tự động ngắm bắn kinh điển

Các tựa trò chơi tiêu biểu như Vampire Survivors hay Brotato đã đặt nền móng xuất sắc cho cơ chế đấu trường khép kín chia theo từng đợt thời gian cố định và cửa hàng vật phẩm làm mới giữa các hiệp đấu. Ưu điểm vượt trội của nhóm sản phẩm này là giao diện thông tin gọn gàng, công thức cộng dồn chỉ số rõ ràng và nhịp độ kinh tế chặt chẽ giữa việc mua vật phẩm ngay hay tích lũy tiền cho đợt kế tiếp. Tuy nhiên, qua phân tích chuyên sâu dưới góc nhìn thiết kế cơ chế chiến đấu, nhóm trò chơi này vẫn tồn tại ba khoảng trống có thể cải tiến: thứ nhất, nhân vật hầu như không có bộ chiêu thức chủ động nhiều khe hồi chiêu để người chơi tự tay tung đòn kết liễu hay giải vây; thứ hai, bối cảnh mặt sàn đấu trường thường chỉ là một mặt phẳng đơn sắc lặp lại thiếu điểm nhấn kiến trúc không gian; thứ ba, các chủng loại quái vật đôi khi thiếu sự phân vai đội hình rõ rệt như lính cận chiến, lính siêu cấp, lính pháp sư và lính xe pháo tầm xa.

#### 1.1.2.2. Khảo sát chế độ đấu trường cường hóa lõi nâng cấp và định vị giải pháp đề tài

Ở chiều ngược lại, các chế độ chơi hiện đại như Võ Đài hay Đấu Trường Hỗn Loạn trong Liên Minh Huyền Thoại lại gây ấn tượng mạnh nhờ hệ thống Thẻ Lõi Nâng Cấp chia thành ba bậc Bạc, Vàng, Kim Cương với cơ chế đổi lại từng thẻ độc lập, cùng bố cục thanh giao diện đáy hiển thị trực quan đồng thời bảng tám chỉ số chiến đấu, khung chân dung tướng, cụm bốn ô kỹ năng và khay sáu ô trang bị. Tổng hợp ưu điểm từ cả hai hướng tiếp cận trên, đề tài ARAM Mayhem Campaign xác lập giải pháp thiết kế toàn diện như trình bày trong bảng đối sánh dưới đây.

| Tiêu chí đối sánh chuyên môn | Trò chơi sinh tồn cổ điển | Đấu trường trực tuyến truyền thống | Giải pháp tích hợp tại đề tài ARAM Mayhem Campaign |
| :--- | :--- | :--- | :--- |
| Cơ chế tấn công cơ bản | Tự động khai hỏa hoàn toàn, ít thao tác chủ động | Nhấp chuột định vị mục tiêu liên tục cường độ cao | Vũ khí rời tự động xoay ngắm mục tiêu gần nhất thông minh, giảm mỏi tay khi dọn lính |
| Hệ thống kỹ năng nhân vật | Không có hoặc chỉ có một kỹ năng lướt đơn giản | Bốn kỹ năng phức tạp phụ thuộc năng lượng tiêu hao | Bộ ba kỹ năng chủ động Q, E, SPACE độc bản theo bốn vị tướng, vận hành thuần theo thời gian hồi chiêu |
| Kiến trúc đối tượng vũ khí | Gắn cứng vào thông số nhân vật khó tách rời | Quy đổi trừu tượng thành chỉ số cộng thêm | Đối tượng dữ liệu vũ khí độc lập hiển thị trực quan bên thân tướng và hỗ trợ trang bị động |
| Hệ thống nâng cấp sức mạnh | Chọn ngẫu nhiên khi lên cấp đơn lẻ | Mua ghép trang bị theo công thức cây phức tạp | Kết hợp bảy Phúc lợi đầu trận, mười hai Lõi nâng cấp ba bậc và Cửa hàng sáu ô hoàn tiền năm mươi phần trăm |
| Không gian đấu trường và kẻ địch | Sân phẳng đơn điệu, quái vật hình khối đơn giản | Bản đồ rộng nhiều đường, thời gian trận đấu dài | Bản đồ Cầu Đấu Trường song sinh thái cô đọng 7 đợt cùng 4 chủng loại lính và Trùm Sứ Giả Khe Nứt 100.000 máu |

## 1.2. Cơ sở lý thuyết về nền tảng công nghệ Godot Engine 4 và ngôn ngữ GDScript 2.0

### 1.2.1. Kiến trúc cây phân cảnh và hệ thống nút thực thể đa tầng

Godot Engine phiên bản 4.x là một nền tảng phát triển trò chơi mã nguồn mở hiện đại, nổi bật với kiến trúc hướng thành phần dựa trên khái niệm thống nhất về Cây Phân Cảnh và Nút Thực Thể. Khác với các công cụ yêu cầu tách biệt cứng nhắc giữa đối tượng khung cảnh và thành phần hành vi, trong Godot Engine, mỗi nút là một đơn vị chức năng nguyên tử sở hữu các thuộc tính chuyên biệt như biến đổi tọa độ không gian hai chiều, thân vật lý động học, vùng phát hiện va chạm, đối tượng hiển thị hình ảnh hoặc bộ phát luồng âm thanh.

#### 1.2.1.1. Nguyên lý tổ hợp thành phần thông qua phân cảnh đóng gói độc lập

Khi một tập hợp các nút có quan hệ cha con được cấu hình hoàn chỉnh để biểu diễn một đối tượng nghiệp vụ cụ thể như một vị tướng, một thanh đại kiếm hay một lính xe pháo, nhánh cây đó được lưu trữ thành tệp phân cảnh đóng gói độc lập mang phần mở rộng chuẩn của nền tảng. Nguyên lý tổ hợp cho phép một phân cảnh cha nhúng hoặc khởi tạo động hàng loạt bản sao của phân cảnh con ngay trong thời gian chạy mà vẫn bảo toàn tính đóng gói nội bộ. Trong đề tài này, nguyên lý đó được vận dụng trực tiếp để tách biệt hoàn toàn bốn phân cảnh nhân vật người chơi gồm PlayerAD.tscn, PlayerBruiser.tscn, PlayerTank.tscn, PlayerMage.tscn với bốn phân cảnh mô hình vũ khí rời và năm phân cảnh thực thể kẻ địch, tạo tiền đề kỹ thuật cho việc mở rộng kho tướng mới mà không làm xáo trộn cấu trúc phân cảnh chính Game.tscn.

#### 1.2.1.2. Chu trình sống của thực thể và đồng bộ hóa khung hình vật lý hai chiều

Mỗi nút thực thể tham gia vào cây phân cảnh đều tuân theo một chu trình sống xác định chặt chẽ do vòng lặp chính của công cụ điều phối:

- Hàm khởi tạo sẵn sàng được kích hoạt đúng một lần khi nút và toàn bộ các nút con trực thuộc đã được gắn kết đầy đủ vào cây phân cảnh, đóng vai trò thiết lập tham chiếu nội bộ, đăng ký nhóm định danh và kết nối các kênh tín hiệu.
- Hàm cập nhật khung hình hiển thị được gọi theo tần suất quét màn hình kèm tham số độ trễ thời gian thực giữa hai khung hình liên tiếp, phù hợp để xử lý các phép nội suy góc quay mượt mà của vũ khí, hiệu ứng lắc lư khi bước đi, bộ đếm hồi chiêu giao diện và hiệu ứng rung chấn máy quay.
- Hàm cập nhật chu kỳ vật lý vận hành theo bước thời gian cố định sáu mươi lần mỗi giây, đảm bảo mọi phép tính vận tốc chuyển động trượt, đẩy lùi quán tính, tách đàn quái vật và kiểm tra va chạm thân vật lý CharacterBody2D diễn ra nhất quán tuyệt đối bất kể tốc độ làm tươi màn hình phần cứng thay đổi.

### 1.2.2. Hệ thống tài nguyên hướng dữ liệu và ngôn ngữ lập trình định kiểu tĩnh GDScript 2.0

Bên cạnh kiến trúc phân cảnh linh hoạt, sức mạnh cốt lõi giúp Godot Engine 4 phù hợp lý tưởng cho các dự án có hệ thống chỉ số phức tạp nằm ở sự kết hợp giữa lớp dữ liệu Resource và ngôn ngữ kịch bản GDScript 2.0 thế hệ mới.

#### 1.2.2.1. Cơ chế tuần tự hóa dữ liệu cấu hình thông qua lớp tài nguyên tùy biến

Lớp cơ sở Resource trong Godot Engine là một vùng chứa dữ liệu nhẹ, hỗ trợ khai báo định danh lớp toàn cục và xuất bản các thuộc tính cấu hình ra trình biên tập trực quan để lưu trữ thành các tệp dữ liệu văn bản có cấu trúc mang phần mở rộng .tres. Cơ chế nạp tài nguyên của hệ thống tự động quản lý bộ nhớ đệm tham chiếu, nghĩa là khi nhiều thành phần giao diện và thực thể chiến đấu cùng truy xuất một tệp dữ liệu tướng hoặc dữ liệu trang bị, công cụ chỉ nạp tệp đó vào bộ nhớ duy nhất một lần. Nhờ vậy, việc cân bằng lại sát thương vũ khí, thời gian hồi chiêu kỹ năng phụ hay giá bán trang bị có thể thực hiện hoàn toàn trên tệp dữ liệu mà không cần chỉnh sửa logic điều khiển.

#### 1.2.2.2. Mô hình truyền thông điệp hướng sự kiện phi ghép nối qua tín hiệu nội sinh

GDScript 2.0 cung cấp hệ thống định kiểu tĩnh nghiêm ngặt cho biến, mảng có kiểu phần tử xác định và chữ ký hàm trả về, giúp trình phân tích cú pháp phát hiện sớm các bất tương thích kiểu dữ liệu trước khi khởi chạy đồng thời tối ưu hóa tốc độ thực thi mã máy ảo. Đặc biệt, ngôn ngữ tích hợp sẵn từ khóa khai báo tín hiệu nội sinh kết hợp hàm ẩn danh truyền trực tiếp làm đối số phản hồi. Khi áp dụng mô hình mẫu thiết kế Quan sát viên thông qua một đối tượng kênh sự kiện toàn cục, bên phát sự kiện như viên đạn trúng đích chỉ cần phát thông điệp kèm lượng sát thương mà hoàn toàn không cần biết có bao nhiêu thực thể lõi nâng cấp, bộ đếm điểm hay bộ tổng hợp âm thanh đang lắng nghe và xử lý phản hồi ở phía sau.

## 1.3. Cơ sở toán học, vật lý trò chơi và lý thuyết điều khiển tự động

### 1.3.1. Mô hình hình học giải tích hai chiều trong định vị mục tiêu và kiểm định vùng sát thương

Toàn bộ không gian tác chiến của trò chơi được mô hình hóa trên mặt phẳng tọa độ Đề-các hai chiều có gốc tọa độ đặt tại tâm quảng trường cầu đấu trường, trục hoành hướng sang phải và trục tung hướng xuống dưới. Để tối ưu hóa chi phí tính toán khi quét tìm mục tiêu gần nhất giữa hàng chục thực thể quái vật mỗi 0,08 giây trong tệp weapon_controller.gd, hệ thống thay thế phép khai căn bậc hai tốn kém bằng phép so sánh bình phương khoảng cách Euclid giữa tọa độ người chơi P(xp, yp) và tọa độ kẻ địch E(xe, ye) theo biểu thức:

d^2(P, E) = (xe - xp)^2 + (ye - yp)^2 <= R_max^2

Trong đó R_max là tầm tác chiến hiệu dụng của vũ khí được xác định bằng tổng tầm cơ bản cộng với tầm cộng thêm từ trang bị. Khi thực hiện các đòn chém quét cận chiến hình quạt như Trường Thương của Xin Zhao, Đại Kiếm của Garen hoặc chiêu Đòn Quyết Định, điều kiện một mục tiêu nằm trong vùng sát thương hình quạt bán kính R và góc mở toàn phần 2*theta quanh vector hướng ngắm chuẩn hóa u được xác định đồng thời qua độ dài hình học và tích vô hướng của hai vector đơn vị:

||E - P|| <= R   và   (u . ((E - P) / ||E - P||)) >= cos(theta)

Tương tự, đối với các kỹ năng bắn tia định hướng xuyên thấu trên dải chữ nhật dài L và bán kính bề rộng W như Khóa Ánh Sáng hoặc đại pháo Cầu Vồng Tối Thượng của Lux trong tệp player_skill.gd, phép chiếu vuông góc và tích có hướng hai chiều của vector tương đối r = E - P lên vector trục tia u cho phép kiểm định chính xác tức thì mà không cần tạo lưới va chạm vật lý phức tạp:

0 <= (r . u) <= L   và   |rx * uy - ry * ux| <= W

Ngoài ra, để triệt tiêu hiện tượng các thực thể lính đi xuyên chồng khít lên nhau khi cùng hội tụ về vị trí người chơi, tệp enemy.gd cài đặt giải thuật lực đẩy tách đàn cục bộ trong bán kính lân cận R_sep = 30 điểm ảnh. Với mỗi láng giềng thứ k nằm trong khoảng cách d_k < R_sep, một vector lực đẩy ngược chiều suy giảm tuyến tính theo khoảng cách được cộng dồn vào vận tốc di chuyển:

F_sep = Tong_k [ ((P_self - P_k) / d_k) * F_max * (1 - d_k / R_sep) ]

### 1.3.2. Mô hình toán học tổng hợp chỉ số động, giảm trừ giáp và điểm hồi kỹ năng

Để đảm bảo sự tương thích hoàn hảo với cơ chế tính toán chỉ số chuẩn của dòng trò chơi đấu trường trực tuyến, hệ thống toán học trong tệp player_stats.gd, player.gd và player_skill.gd được chuẩn hóa thông qua bốn công thức nền tảng:

1. Công thức tổng hợp chỉ số động hai tầng có khóa biên an toàn: Với mỗi loại chỉ số S (như Máu tối đa, Sức mạnh công kích, Sức mạnh phép thuật, Tốc độ đánh, Tốc độ di chuyển), giá trị hiệu dụng cuối cùng được tính từ chỉ số gốc của tướng S_base, tổng các lượng cộng thẳng Delta_flat từ mọi nguồn trang bị/lõi và tổng các hệ số phần trăm gia tăng Delta_pct:

S_final = (S_base + Tong(Delta_flat)) * max(0.10, 1.0 + Tong(Delta_pct))

Ngưỡng chặn dưới 0,10 đóng vai trò chốt chặn toán học giúp nhân vật không bao giờ rơi vào trạng thái bất động hoặc tốc độ đánh bằng không ngay cả khi chịu nhiều hệ số giảm trừ bất lợi.

2. Công thức giảm trừ sát thương vật lý phi tuyến theo chỉ số Giáp: Khi người chơi nhận một đòn tấn công có sát thương thô D_raw từ quái vật hoặc trùm cuối, lượng sát thương thực tế D_taken sau khi tính chỉ số Giáp (Armor) tuân theo hàm phân thức tiệm cận dương:

D_taken = max(1.0, D_raw * (100.0 / max(20.0, 100.0 + 5.0 * Armor)) * K_shield)

Trong đó hệ số K_shield bằng 0,50 khi người chơi đang kích hoạt trạng thái Khiên Dũng Cảm của kỹ năng Công Lý Demacia và bằng 1,00 trong trạng thái thông thường. Công thức này đảm bảo mỗi điểm Giáp cộng thêm đều gia tăng tuyến tính lượng máu hiệu dụng của tướng Đỡ Đòn mà không bao giờ dẫn tới trạng thái miễn nhiễm tuyệt đối một trăm phần trăm sát thương.

3. Công thức quy đổi Điểm Hồi Kỹ Năng (Ability Haste) sang thời gian hồi chiêu thực tế: Áp dụng đồng nhất cho cả ba khe kỹ năng Q, E và SPACE của nhân vật với thời gian hồi gốc CD_0:

CD_actual = CD_0 / max(0.20, 1.0 + Ability_Haste / 100.0)

Cơ chế này mang lại lợi ích tăng tiến tuyến tính bền vững: khi Pháp Sư Lux sở hữu 20 Điểm hồi kỹ năng khởi đầu và mua thêm trang bị hoặc nhận lõi Pháp Lực Dồi Dào nâng tổng chỉ số lên 50 Điểm hồi kỹ năng, tốc độ tung bộ ba chiêu thức Q, E, SPACE tăng đúng 1,5 lần mà không phá vỡ cân bằng trò chơi.

4. Công thức tăng tiến sức mạnh quái vật tuyến tính theo đợt đấu: Để giữ nhịp độ thử thách tăng dần hợp lý mà không gây hiện tượng bùng nổ số học theo cấp số nhân, hệ số nhân máu của quái vật ở đợt thứ i (với i chạy từ 1 đến 5 trong tệp wave_data.gd) được xác định theo hàm bậc nhất:

HP_scale(i) = 2.0 + 0.50 * (i - 1)

Đồng thời sát thương tiếp xúc của quái vật được nội suy tuyến tính theo hệ số máu thông qua biểu thức D_enemy = D_0 * (0.65 + 0.35 * HP_scale), giúp người chơi cảm nhận rõ sức ép gia tăng đều đặn qua từng hiệp đấu.

### 1.3.3. Lý thuyết máy trạng thái hữu hạn và tổng hợp tín hiệu âm thanh số điều chế xung mã

Trên phương diện điều khiển tự động hành vi đối phương và xử lý đa phương tiện nội sinh, đồ án ứng dụng hai mô hình lý thuyết kỹ thuật quan trọng:

Thứ nhất là mô hình Máy trạng thái hữu hạn xác định G = (Q, Sigma, delta, q0, F), trong đó Q là tập hữu hạn các trạng thái rời rạc độc lập, Sigma là tập điều kiện sự kiện kích hoạt (như bộ đếm thời gian trạng thái chạm ngưỡng không, khoảng cách tới người chơi hoặc tỷ lệ máu giảm xuống dưới năm mươi phần trăm), delta là hàm chuyển tiếp trạng thái và q0 là trạng thái khởi đầu. Mô hình này được triển khai ở hai cấp độ: cấp độ vĩ mô trong tệp game_manager.gd điều phối bảy trạng thái luồng chiến dịch, và cấp độ vi mô trong tệp final_boss.gd điều khiển bảy trạng thái hành vi chiến đấu của Trùm Cuối Sứ Giả Khe Nứt, đảm bảo tại mọi thời điểm thực thể chỉ thực thi duy nhất một hành vi xác định, loại bỏ hoàn toàn xung đột hoạt ảnh hay chồng chéo chiêu thức.

Thứ hai là lý thuyết Tổng hợp âm thanh số trực tiếp bằng kỹ thuật điều chế xung mã PCM 8-bit đơn kênh ở tần số lấy mẫu chuẩn f_s = 22.050 Hz trong tệp audio_manager.gd. Thay vì phụ thuộc vào các tệp âm thanh thu sẵn bên ngoài làm tăng dung lượng đóng gói, mỗi hiệu ứng âm thanh có thời lượng T giây được biểu diễn thành mảng N = f_s * T mẫu biên độ rời rạc tính toán từ tổ hợp sóng hình sin điều tần tuyến tính, sóng vuông lưỡng cực và nhiễu trắng ngẫu nhiên nhân với đường bao suy giảm biên độ theo hàm mũ e^(-alpha * t). Giải pháp này giúp dự án tự chủ hoàn toàn một trăm phần trăm hiệu ứng âm thanh tác chiến với thời gian khởi tạo dưới mười mili giây ngay khi nạp chương trình.

## 1.4. Kết luận Chương 1

Chương 1 đã phân tích toàn diện bối cảnh phát triển và xác lập bài toán kết hợp sáng tạo giữa nhịp độ trò chơi hành động sinh tồn theo đợt với chiều sâu bộ ba kỹ năng chủ động, hệ thống tướng biểu tượng, lõi nâng cấp đa bậc và giao diện trực quan của dòng trò chơi đấu trường trực tuyến. Đồng thời, chương này đã hệ thống hóa đầy đủ cơ sở lý thuyết về kiến trúc cây phân cảnh, lớp tài nguyên hướng dữ liệu, kênh tín hiệu sự kiện của Godot Engine 4 cùng các mô hình toán học hình học giải tích, công thức chỉ số động, máy trạng thái hữu hạn và tổng hợp sóng âm thanh số. Đây chính là nền tảng khoa học vững chắc để bước sang phân tích và thiết kế chi tiết kiến trúc toàn hệ thống trong Chương 2.

# CHƯƠNG 2: PHÂN TÍCH VÀ THIẾT KẾ KIẾN TRÚC HỆ THỐNG TRÒ CHƠI

## 2.1. Kiến trúc tổng thể hệ thống hướng dữ liệu kết hợp kênh sự kiện trung tâm

### 2.1.1. Phân tầng kiến trúc bốn lớp và tổ chức các đối tượng quản trị toàn cục

Để đáp ứng yêu cầu mở rộng linh hoạt số lượng tướng, vũ khí, trang bị và lõi nâng cấp mà không tạo ra sự phụ thuộc chéo phức tạp giữa các tệp mã nguồn, kiến trúc tổng thể của trò chơi ARAM Mayhem Campaign được phân rã rõ ràng thành bốn tầng chức năng độc lập giao tiếp một chiều từ trên xuống thông qua tham chiếu dữ liệu và giao tiếp ngang hàng thông qua kênh tín hiệu sự kiện:

- Tầng thứ nhất (Tầng Quản trị Toàn cục - Autoload Singletons): Gồm năm mô-đun đơn bản tồn tại xuyên suốt vòng đời ứng dụng là combat_events.gd, game_manager.gd, currency_manager.gd, score_manager.gd và audio_manager.gd.
- Tầng thứ hai (Tầng Định nghĩa Dữ liệu Thuần túy - Data Resources): Quy tụ bảy lớp tài nguyên kế thừa Resource gồm character_data.gd, weapon_data.gd, item_data.gd, augment_data.gd, bonus_data.gd, wave_data.gd, stat_modifier.gd (cùng boss_data.gd dự phòng tham số hóa) với ba mươi ba tệp dữ liệu .tres cấu hình cụ thể cho tướng, vũ khí, phúc lợi, lõi nâng cấp và trang bị.
- Tầng thứ ba (Tầng Thực thể Tác chiến và Nghiệp vụ - Gameplay Entities & Systems): Bao gồm điều phối màn chơi game.gd, đấu trường arena.gd, thực thể người chơi player.gd, hệ thống chỉ số player_stats.gd, bộ điều khiển vũ khí weapon_controller.gd, hệ thống ba kỹ năng player_skill.gd, túi đồ inventory.gd, bộ sinh quái enemy_spawner.gd, các thực thể lính enemy.gd, trùm cuối final_boss.gd, kho tái sử dụng object_pool.gd, cùng các bộ quản lý shop_manager.gd, augment_manager.gd và bonus_manager.gd.
- Tầng thứ tư (Tầng Trình diễn Giao diện Người dùng - Presentation UI): Bao gồm main_menu.gd, character_select_ui.gd, bonus_reveal_ui.gd, giao diện chiến đấu thanh đáy hud.gd, bảng chọn lõi augment_ui.gd, cửa hàng shop_ui.gd và bảng tổng kết result_ui.gd.

![Sơ đồ kiến trúc tổng thể phân tầng bốn lớp và kênh sự kiện trung tâm](img/so_do_1_kien_truc_phan_tang.png)

*Hình 2.1: Sơ đồ kiến trúc tổng thể phân tầng bốn lớp và kênh sự kiện trung tâm CombatEvents.*

#### 2.1.1.1. Vai trò điều phối trạng thái chiến dịch của các mô-đun đơn bản tự khởi chạy

Trong nhóm năm mô-đun toàn cục, tệp game_manager.gd đóng vai trò bộ não điều phối luồng trạng thái vĩ mô của ứng dụng thông qua kiểu liệt kê mười trạng thái trong enum GameState gồm: MENU, CHARACTER_SELECT, BONUS_REVEAL, WAVE_COMBAT, AUGMENT_PICK, SHOP, PREP_WAVE, FINAL_SHOP, BOSS_WAVE và RESULT. Mô-đun này cũng tự động đăng ký các phím điều khiển qua hàm _setup_input_map(), lưu trữ thông tin vị tướng đã chọn từ màn hình chọn tướng, kích hoạt đếm thời gian sinh tồn thực tế và điều phối chuyển tiếp sang màn hình kết thúc trận. Song hành cùng đó, tệp currency_manager.gd quản lý ngân sách vàng hiện hữu, tổng lượng vàng thu thập tích lũy cùng hệ số nhân vàng từ phúc lợi (bonus_gold_multiplier) hoặc đợt chuẩn bị (wave_gold_multiplier); tệp score_manager.gd tự động lắng nghe tín hiệu tiêu diệt quái và hạ gục trùm để tính toán tổng điểm chiến dịch và ghi lưu bền vững kỷ lục điểm cao nhất xuống tệp cấu hình highscore.cfg.

#### 2.1.1.2. Thiết kế kênh phát tán tín hiệu tác chiến trung tâm giảm thiểu phụ thuộc chéo

Điểm sáng kiến trúc nổi bật nhất của hệ thống nằm ở mô-đun kênh sự kiện trung tâm combat_events.gd. Thay vì để lớp viên đạn phải giữ tham chiếu trực tiếp tới lớp túi đồ, lớp âm thanh, lớp thống kê điểm và từng hiệu ứng lõi nâng cấp, mô-đun này định nghĩa mười hai kênh tín hiệu chuẩn hóa chia thành ba nhóm nghiệp vụ rõ rệt như thể hiện trong bảng đặc tả dưới đây.

| Nhóm tín hiệu sự kiện | Tên tín hiệu khai báo trong combat_events.gd | Danh sách tham số truyền tải | Các phân hệ đăng ký lắng nghe và phản hồi tự động |
| :--- | :--- | :--- | :--- |
| Nhóm sự kiện chiến đấu | attack(weapon, projectile) | Bộ điều khiển vũ khí, viên đạn vừa bắn | AudioManager phát âm bắn; Lõi Xả Đạn Hàng Loạt và Cuồng Cung phóng thêm đạn phụ |
| Nhóm sự kiện chiến đấu | hit(target, damage, is_crit) | Mục tiêu trúng đòn, sát thương, cờ chí mạng | Player tính hút máu theo tỷ lệ; Lõi Cú Đấm Thần Bí giảm 0.3s hồi chiêu Q, E, SPACE |
| Nhóm sự kiện chiến đấu | crit(target, damage) | Mục tiêu trúng đòn chí mạng, sát thương | AudioManager kích hoạt hợp âm chí mạng ba nốt cao tần |
| Nhóm sự kiện chiến đấu | kill(enemy) | Thực thể quái vật vừa bị tiêu diệt | ScoreManager cộng số mạng hạ gục; HUD cập nhật bộ đếm; Lõi Săn Đầu Người tích cộng dồn |
| Nhóm sự kiện chiến đấu | take_damage(amount, source) | Lượng máu mất thực tế, thực thể gây sát thương | Lõi Giáp Gai phát nổ sóng phản chấn diện rộng lên kẻ địch xung quanh |
| Nhóm sự kiện chiến đấu | skill_cast(skill_id) | Mã định danh kỹ năng Q, E hoặc SPACE vừa tung | Lõi Vũ Khí Siêu Nhiên phóng tám tia đạn cường hóa tỏa tròn 360 độ |
| Nhóm kinh tế và đợt đấu | gold_changed(new_total) | Tổng số lượng vàng hiện có sau biến động | Thanh HUD đáy, góc phải HUD và giao diện ShopUI cập nhật tức thời số dư vàng |
| Nhóm kinh tế và đợt đấu | wave_started(idx) / wave_ended(idx) | Số thứ tự đợt đấu hiện hành từ 1 đến 7 | Game điều phối chuyển tiếp sang bảng chọn Lõi, Cửa hàng hoặc Trận đấu Trùm |
| Nhóm sự kiện đấu trùm | boss_spawned / boss_hp_changed / boss_defeated | Thực thể trùm, máu hiện tại, máu tối đa, cờ pha 2 | HUD ẩn đồng hồ đợt, bật thanh BossHPBar 100.000 máu, đổi nhãn Pha 2 Cuồng Nộ |

### 2.1.2. Thiết kế cấu trúc lớp tài nguyên dữ liệu và cơ chế khóa nguồn biến đổi chỉ số

#### 2.1.2.1. Đặc tả năm lớp dữ liệu cấu hình cốt lõi của hệ thống

Toàn bộ dữ liệu tĩnh của trò chơi được chuẩn hóa thành các lớp kế thừa Resource có định kiểu chặt chẽ:

- Lớp CharacterData (character_data.gd): Quản lý định danh tướng, tên hiển thị, đường dẫn phân cảnh thực thể riêng, màu sắc chủ đạo, mười một chỉ số gốc (Máu tối đa, Hồi máu mỗi giây, Hút máu, Sức mạnh công kích, Sức mạnh phép thuật, Tốc độ đánh, Tỷ lệ chí mạng, Sát thương chí mạng, Điểm hồi kỹ năng, Tốc độ di chuyển, Giáp), tham chiếu đối tượng vũ khí khởi đầu và trọn bộ thông số tên gọi, mã định danh, thời gian hồi chiêu, mô tả chi tiết cho cả Kỹ năng Chính SPACE lẫn hai Kỹ năng Phụ Q và E.
- Lớp WeaponData (weapon_data.gd): Định nghĩa mã vũ khí, tên hiển thị, kiểu cơ chế (PROJECTILE bắn đạn tầm xa, MELEE chém quét cận chiến, AOE phóng cầu nổ diện rộng), tham chiếu hình ảnh và phân cảnh mô hình vũ khí rời, độ lệch vị trí cầm nắm hold_offset, tọa độ đầu nòng muzzle_offset, kích thước hiển thị, hệ số nhân sát thương, cờ tính theo phép thuật uses_ap, tầm bắn cơ bản, vận tốc đạn, số lần xuyên thấu, số lần nảy, bán kính nổ và lực đẩy lùi.
- Lớp ItemData (item_data.gd) và AugmentData (augment_data.gd): Cấu hình danh mục mười trang bị cửa hàng và mười hai lõi nâng cấp, mỗi tài nguyên chứa mảng các phần tử biến đổi chỉ số StatModifier cùng mảng các đối tượng hành vi đặc biệt kế thừa lớp cơ sở AugmentEffect.
- Lớp WaveData (wave_data.gd): Đóng gói cấu hình thời lượng đợt đấu, chu kỳ sinh quái, trần số lượng quái tối đa trên sân, hệ số máu tuyến tính, hệ số nhân vàng, cờ đợt chuẩn bị, cờ đợt đấu trùm và bộ bốn trọng số xác suất xuất hiện cho bốn chủng loại lính.

#### 2.1.2.2. Giải thuật quản lý biến đổi chỉ số theo định danh nguồn gốc độc lập

Trong một trò chơi có nhiều nguồn gia tăng sức mạnh tạm thời và vĩnh viễn đan xen nhau (như sáu ô trang bị có thể mua đi bán lại, ba kỹ năng Q, E, SPACE kích hoạt bùa lợi ngắn hạn trong vài giây, cùng các lõi nâng cấp cộng dồn vĩnh viễn), việc cộng trừ trực tiếp vào biến chỉ số gốc rất dễ dẫn tới sai lệch tích lũy dấu phẩy động sau nhiều đợt giao dịch. Để bảo toàn độ chính xác tuyệt đối, lớp player_stats.gd thiết kế từ điển danh sách các bản ghi biến đổi gắn kèm chuỗi khóa định danh nguồn gốc:

- Trang bị nằm ở ô thứ i trong túi đồ sử dụng khóa định danh riêng theo mã trang bị và vị trí ô. Khi người chơi bán món đồ đó tại cửa hàng, phương thức remove_modifiers_from chỉ quét xóa đúng các bản ghi mang khóa nguồn tương ứng rồi tính toán lại tổng chỉ số sạch từ đầu.
- Tương tự, tệp player_skill.gd tách bạch hoàn toàn ba hằng số khóa nguồn độc lập là active_skill_buff cho kỹ năng SPACE, sub_skill_q_buff cho kỹ năng Q và sub_skill_e_buff cho kỹ năng E. Nhờ kiến trúc này, khi người chơi điều khiển Garen vừa bật Q tăng tốc chạy 1,5 giây vừa bật SPACE kích hoạt giáp dũng cảm 4,0 giây, hai hiệu ứng hết hạn ở hai thời điểm khác nhau vẫn thu hồi chính xác từng phần chỉ số riêng mà không triệt tiêu nhầm bùa lợi đang còn hiệu lực.

![Sơ đồ luồng dữ liệu hướng tài nguyên và cơ chế khóa nguồn biến đổi chỉ số động](img/so_do_2_luong_du_lieu_va_chi_so.png)

*Hình 2.2: Mô hình luồng dữ liệu hướng tài nguyên Resource và cơ chế khóa nguồn biến đổi chỉ số động trong PlayerStats.*

## 2.2. Thiết kế phân hệ bốn vị tướng biểu tượng, đối tượng vũ khí rời và bộ ba kỹ năng chủ động

### 2.2.1. Kiến trúc tách biệt thực thể người chơi và mô-đun đối tượng vũ khí độc lập

Nhằm tối đa hóa tính sáng tạo và khả năng mở rộng kho nhân vật cũng như kho vũ khí về sau, đề tài loại bỏ cách làm gắn cứng hình ảnh vũ khí vào thân nhân vật, thay vào đó thiết lập kiến trúc tách rời hoàn toàn giữa thực thể Tướng và thực thể Đối tượng Vũ khí.

#### 2.2.1.1. Thiết kế bốn phân cảnh tướng chuyên biệt và cơ chế nạp động mô hình vũ khí

Hệ thống người chơi được tổ chức thành phân cảnh cơ sở Player.tscn (đã tinh giản gọn gàng khung hình học thân nhân vật, loại bỏ các chi tiết tay thừa để ưu tiên hiển thị sắc nét hình ảnh tướng nhìn từ đỉnh đầu xuống) và bốn phân cảnh kế thừa chuyên biệt đặt riêng cho bốn vị tướng: PlayerAD.tscn (Vayne), PlayerBruiser.tscn (Xin Zhao), PlayerTank.tscn (Garen) và PlayerMage.tscn (Lux). Trong tệp player.gd, phương thức equip_weapon(new_weapon) cho phép bất kỳ thực thể nhân vật nào tiếp nhận một đối tượng dữ liệu WeaponData bất kỳ tại thời điểm khởi tạo hoặc ngay giữa trận đấu, sau đó chuyển giao dữ liệu xuống WeaponController thông qua hàm set_weapon_data và phát tín hiệu weapon_changed đồng bộ giao diện.

Khi tiếp nhận WeaponData, bộ điều khiển weapon_controller.gd tự động dựng mô hình vũ khí rời gắn lên khớp xoay GunPivot bên cạnh thân nhân vật với độ lệch cầm nắm chuẩn xác: Nỏ Bạc Bóng Đêm (WeaponCrossbowAD.tscn, tầm xa 360px) cho Vayne, Trường Thương Tể Tướng (WeaponSpearBruiser.tscn, tầm cận chiến 105px) cho Xin Zhao, Đại Kiếm Demacia (WeaponGreatswordTank.tscn, tầm cận chiến 110px) cho Garen và Trượng Ánh Sáng (WeaponStaffMage.tscn, tầm trung 245px) cho Lux. Bảng dưới đây tổng hợp đầy đủ hệ thống chỉ số cơ sở và thông số vũ khí khởi đầu của bốn lớp tướng đã được cân bằng thực nghiệm.

| Thông số thiết kế | Vayne - Xạ Thủ (AD) | Xin Zhao - Đấu Sĩ | Garen - Đỡ Đòn (Tank) | Lux - Pháp Sư (AP) |
| :--- | :--- | :--- | :--- | :--- |
| Tệp dữ liệu cấu hình | ad_marksman.tres | bruiser.tres | tank.tres | mage_ap.tres |
| Phân cảnh thực thể riêng | PlayerAD.tscn | PlayerBruiser.tscn | PlayerTank.tscn | PlayerMage.tscn |
| Máu tối đa / Hồi máu giây | 100 HP / 1.0 HP/s | 125 HP / 2.0 HP/s | 155 HP / 3.5 HP/s | 80 HP / 1.0 HP/s |
| Công kích AD / Phép AP | 18 AD / 0 AP | 22 AD / 0 AP | 16 AD / 0 AP | 10 AD / 35 AP |
| Tốc độ đánh cơ bản | 1.85 đòn/giây | 1.05 đòn/giây | 0.78 đòn/giây | 0.92 đòn/giây |
| Tỷ lệ / Sát thương chí mạng | 15% / 175% | 10% / 165% | 5% / 150% | 10% / 175% |
| Giáp / Hút máu / Hồi chiêu | 5 Giáp / 0% / 0 Haste | 10 Giáp / 8% / 5 Haste | 18 Giáp / 0% / 0 Haste | 3 Giáp / 0% / 20 Haste |
| Tốc độ di chuyển gốc | 240 px/s | 245 px/s | 205 px/s | 230 px/s |
| Đối tượng vũ khí khởi đầu | Nỏ Bạc Bóng Đêm | Trường Thương Tể Tướng | Đại Kiếm Demacia | Trượng Ánh Sáng |
| Cơ chế và tầm đánh vũ khí | Bắn đạn xa (360 px) | Quét cận chiến (105 px) | Bổ quét 180 độ (110 px) | Cầu nổ AoE 85px (245 px) |

#### 2.2.1.2. Giải thuật tự động quét mục tiêu gần nhất và ba hình thái công kích cơ bản

Trong quá trình tác chiến, khớp xoay GunPivot nội suy góc quay mượt mà về phía mục tiêu gần nhất nằm trong tầm hiệu dụng với hệ số tốc độ góc 22 rad/s, đồng thời tự động lật đối xứng trục dọc đối với vũ khí tầm xa khi góc ngắm hướng sang nửa trái màn hình để hình ảnh nỏ và trượng luôn thuận chiều thị giác. Ba hình thái công kích tạo nên sự phân hóa lối chơi sâu sắc:

- Hình thái bắn đạn đơn tốc độ cao (PROJECTILE) của Vayne duy trì ưu thế tầm bắn vượt trội 360 điểm ảnh và tốc độ bắn nhanh nhất 1,85 đòn/giây, chuyên trị tiêu diệt mục tiêu đơn lẻ từ khoảng cách an toàn.
- Hình thái cận chiến quét vùng quạt (MELEE) của Xin Zhao và Garen giới hạn tầm đánh ở mức áp sát 105 - 110 điểm ảnh nhưng sát thương diện rộng toàn bộ kẻ địch trong cung quét 130 độ đến 185 độ kèm hiệu ứng vệt lưỡi thương/đại kiếm bán nguyệt và lực đẩy lùi mạnh; riêng đòn bổ của Garen được cộng thêm 80% chỉ số Giáp trực tiếp vào sát thương gốc.
- Hình thái đạn phép phát nổ diện rộng (AOE) của Lux phóng quả cầu năng lượng tầm trung 245 điểm ảnh, khi chạm mục tiêu đầu tiên sẽ kích nổ vùng bán kính 85 điểm ảnh gây sát thương phép thuật tỷ lệ 155% AP lên toàn bộ bầy lính lân cận.

### 2.2.2. Thiết kế hệ thống mười hai kỹ năng chủ động trên ba phím tắt chiến thuật

Để khắc họa trọn vẹn bản sắc bốn vị tướng biểu tượng của Liên Minh Huyền Thoại, tệp player_skill.gd thiết kế đồng bộ ba khe kỹ năng chủ động độc lập gồm Kỹ năng Phụ 1 trên phím Q, Kỹ năng Phụ 2 trên phím E và Kỹ năng Chính trên phím SPACE.

#### 2.2.2.1. Bộ kỹ năng của Vayne Xạ Thủ Bóng Đêm và Xin Zhao Đấu Sĩ Tể Tướng

Nhóm hai vị tướng thiên về sát thương vật lý và tốc độ đánh sở hữu chuỗi kết hợp chiêu thức linh hoạt giữa cơ động, khống chế đẩy lùi và cường hóa trạng thái chiến đấu:

- Đối với Vayne (ad_marksman.tres):
  - Kỹ năng Q - Nhào Lộn và Tên Bạc (hồi chiêu gốc 3,5 giây): Thực hiện cú nhào lộn nhanh 150 điểm ảnh theo hướng di chuyển trong 0,14 giây kèm miễn nhiễm sát thương thoáng chốc, đồng thời lập tức bắn một Mũi Tên Bạc cường hóa vào kẻ địch gần nhất gây sát thương bằng 140% AD cộng thêm sát thương chuẩn bằng 8% máu tối đa của mục tiêu (giới hạn trần 600 điểm lên Trùm Cuối).
  - Kỹ năng E - Kết Án (hồi chiêu gốc 7,5 giây): Khai hỏa mũi tên hạng nặng đẩy lùi mục tiêu với xung lực 380 đơn vị và gây 115% AD sát thương kèm làm choáng 1,2 giây; đặc biệt nếu quỹ đạo đẩy lùi ép mục tiêu va chạm vào rìa tường đấu trường cầu, kỹ năng kích hoạt thêm 100% AD sát thương cộng thêm chí mạng.
  - Kỹ năng SPACE - Giờ Khắc Cuối Cùng (hồi chiêu gốc 10,0 giây): Đưa Vayne tiến vào trạng thái Thợ Săn Bóng Đêm kéo dài 4,5 giây, lướt ẩn thân bất khả xâm phạm trong 0,8 giây đầu và nhận đồng thời ba bùa lợi gồm +35% Sức mạnh công kích, +50% Tốc độ đánh và +25% Tốc độ di chuyển.
- Đối với Xin Zhao (bruiser.tres):
  - Kỹ năng Q - Liên Hoàn Tam Kích (hồi chiêu gốc 4,5 giây): Tung ba mũi thương liên hoàn về phía trước trong tầm 195 điểm ảnh gây tổng cộng 210% AD sát thương vật lý, hất tung làm choáng các mục tiêu trúng đòn trong 0,75 giây và lập tức rút ngắn 1,0 giây thời gian hồi chiêu hiện tại của cả hai kỹ năng E và SPACE.
  - Kỹ năng E - Can Trường (hồi chiêu gốc 6,5 giây): Đột kích lao thẳng tới vị trí kẻ địch gần nhất trong bán kính 265 điểm ảnh, phát nổ xung kích bán kính 125 điểm ảnh gây 110% AD + 60% AP sát thương, làm chậm 40% tốc độ di chuyển của lính địch trong 2,0 giây và tăng cho Xin Zhao +45% Tốc độ đánh trong 3,5 giây.
  - Kỹ năng SPACE - Bán Nguyệt Thương (hồi chiêu gốc 11,0 giây): Quét vòng thương 360 độ bán kính 185 điểm ảnh gây 160% AD cộng 15% lượng máu hiện tại của mục tiêu, hất văng toàn bộ lính áp sát ra xa với xung lực 340 và kích hoạt trạng thái cuồng chiến nhận +35% Tốc độ di chuyển cùng +20% Hút máu trong 4,0 giây.

#### 2.2.2.2. Bộ kỹ năng của Garen Đỡ Đòn Tiên Phong và Lux Pháp Sư Ánh Sáng

Nhóm hai vị tướng thiên về càn quét diện rộng, chống chịu tuyến đầu và kiểm soát đám đông tầm xa được thiết kế với sự cộng hưởng chặt chẽ giữa chỉ số Giáp, Điểm hồi kỹ năng và trạng thái đánh dấu khống chế:

- Đối với Garen (tank.tres):
  - Kỹ năng Q - Đòn Quyết Định (hồi chiêu gốc 4,5 giây): Bứt tốc nhận +35% Tốc độ di chuyển trong 1,5 giây và giáng đại kiếm xuống vùng quạt phía trước bán kính 155 điểm ảnh, gây 145% AD + 80% Giáp sát thương vật lý đồng thời làm câm lặng/choáng mục tiêu trong 1,0 giây.
  - Kỹ năng E - Phán Quyết (hồi chiêu gốc 7,5 giây): Duy trì vòng xoay đại kiếm liên tục quanh thân trong suốt 3,0 giây với bán kính 155 điểm ảnh trong khi Garen vẫn tự do di chuyển; cứ mỗi 0,35 giây (tổng cộng tám nhịp xoay) gây 45% AD + 35% Giáp sát thương diện rộng lên toàn bộ đàn quái bao vây.
  - Kỹ năng SPACE - Công Lý Demacia (hồi chiêu gốc 10,5 giây): Bật Khiên Dũng Cảm giảm 50% mọi sát thương nhận vào kèm phát sóng phản chấn trong 4,0 giây, đồng thời triệu hồi Thanh Đại Kiếm Ánh Sáng giáng từ bầu trời xuống mục tiêu gây sát thương diện rộng bán kính 165 điểm ảnh bằng 150% AD cộng thêm 25% lượng máu đã mất của kẻ địch.
- Đối với Lux (mage_ap.tres):
  - Kỹ năng Q - Khóa Ánh Sáng (hồi chiêu gốc 4,0 giây): Phóng luồng cầu ánh sáng dài 340 điểm ảnh xuyên thấu tối đa hai mục tiêu đầu tiên trên đường bay, gây 145% AP sát thương phép và trói chân bất động chúng trong 1,5 giây.
  - Kỹ năng E - Quả Cầu Ánh Sáng (hồi chiêu gốc 6,0 giây): Quăng vùng dị điểm quang năng bán kính 130 điểm ảnh tới cụm quái gần nhất trong tầm 290 điểm ảnh, làm chậm 40% tốc độ chạy của kẻ địch và kích nổ gây 185% AP sát thương diện rộng.
  - Kỹ năng SPACE - Cầu Vồng Tối Thượng (hồi chiêu gốc 8,5 giây): Khai hỏa tia đại pháo ánh sáng xuyên màn hình dài 520 điểm ảnh gây 300% AP sát thương phép; đặc biệt nếu mục tiêu đang chịu trạng thái trói chân hoặc làm chậm từ chiêu Q/E (kiểm định qua hàm is_cc_marked), tia đại pháo kích hoạt nội tại Chói Lòa gây thêm 25% sát thương tổng (tương đương 375% AP), đồng thời duy trì vòng hào quang quang năng quanh thân trong 3,5 giây.

## 2.3. Thiết kế hệ sinh thái quái vật, trùm cuối Sứ Giả Khe Nứt và bản đồ cầu song sinh thái

### 2.3.1. Phân loại bốn chủng loại lính đấu trường, cơ chế khống chế và giải thuật tách đàn

Tương ứng với việc tách bốn phân cảnh tướng người chơi, nhóm thực thể đối phương cũng được tách biệt hoàn toàn vào thư mục phân cảnh riêng với bốn chủng loại lính mang ngoại hình và vai trò chiến thuật chuẩn Liên Minh Huyền Thoại được điều khiển thống nhất qua lớp Enemy (enemy.gd):

| Chủng loại thực thể đối phương | Tệp phân cảnh | Máu cơ sở gốc | Tốc độ di chuyển | Sát thương gốc | Vàng rơi gốc | Hành vi chiến thuật đặc trưng trên đấu trường |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Lính Đánh Gần Đội Đỏ | EnemyBasic.tscn | 35 HP | 125 px/s | 12 sát thương | 3 Vàng | Tiến quân theo bầy đông đảo, áp sát gây sát thương tiếp xúc trực diện |
| Lính Siêu Cấp Xung Kích | EnemyFast.tscn | 26 HP | 190 px/s | 10 sát thương | 4 Vàng | Tốc độ di chuyển cao vượt trội, ép góc buộc người chơi dùng kỹ năng cơ động |
| Lính Đánh Xa Pháp Sư | EnemyRanged.tscn | 24 HP | 105 px/s | 11 sát thương | 5 Vàng | Giữ khoảng cách 250px, lùi giãn cự ly khi người chơi tiến gần và bắn đạn phép 310px/s |
| Lính Xe Pháo Hạng Nặng | EnemyCannon.tscn | 85 HP | 88 px/s | 18 sát thương | 8 Vàng | Chống chịu bền bỉ, giữ tầm 280px và nã đạn đại bác cỡ lớn gây 135% sát thương |
| Trùm Sứ Giả Khe Nứt | FinalBoss.tscn | 100.000 HP | 115 - 155 px/s | 55 - 110 sát thương | Thưởng 1.000 điểm | Vận hành bằng FSM 7 trạng thái, lao húc tốc độ cao, bắn vòng đạn kép và gọi đệ tử |

Bên cạnh giải thuật tách đàn tự động, lớp Enemy tích hợp đầy đủ ba phương thức phản ứng khống chế gồm apply_knockback nhận xung lực đẩy lùi suy giảm mượt ở tốc độ 950 px/s^2, apply_stun khóa cứng vận tốc và ngắt chu kỳ bắn đạn khi trúng chiêu làm choáng/trói chân, và apply_slow giảm tỷ lệ vận tốc di chuyển đồng thời gắn cờ trạng thái khống chế phục vụ chuỗi liên hoàn kỹ năng của người chơi.

### 2.3.2. Thiết kế quy luật tăng tiến đợt đấu tuyến tính, đợt chuẩn bị kinh tế và máy trạng thái trùm cuối

Chiến dịch được cấu trúc thành bảy đợt đấu có kịch bản nhịp độ tương phản rõ nét do lớp WaveData và bộ sinh quái EnemySpawner điều phối:

- Giai đoạn Đợt 1 đến Đợt 5 (Tăng tiến tuyến tính cường độ cao): Mỗi đợt kéo dài 45 giây; chu kỳ sinh quái rút ngắn dần từ 0,70 giây ở Đợt 1 xuống còn 0,30 giây ở Đợt 5; số lượng quái tối đa hiện diện đồng thời tăng từ 42 lên 82 thực thể; hệ số máu tăng tuyến tính từ 2,0 lần lên 4,0 lần đồng thời tỷ trọng Lính Siêu Cấp, Lính Pháp Sư và Lính Xe Pháo ngày càng chiếm ưu thế so với Lính Đánh Gần cơ bản.
- Giai đoạn Đợt 6 (Đợt Chuẩn Bị Tích Lũy Kinh Tế): Diễn ra trong 35 giây với tốc độ sinh quái cực nhanh 0,22 giây/con nhưng hệ số máu giảm xuống mức 1,30 và hệ số nhân vàng tăng gấp đôi (gold_multiplier = 2.0). Đây là pha giải tỏa áp lực và bùng nổ tài nguyên giúp người chơi thu thập lượng vàng lớn để hoàn thiện bộ sáu trang bị tối thượng tại phiên Cửa hàng cuối (được giảm 50% chi phí làm mới).
- Giai đoạn Đợt 7 (Đại Chiến Trùm Cuối Sứ Giả Khe Nứt 100.000 Máu): Toàn bộ lính thường ngừng sinh tự động để nhường sân khấu cho thực thể FinalBoss (final_boss.gd) sở hữu lượng sinh mệnh khổng lồ 100.000 HP, sát thương va chạm 55 và sát thương lao húc 110. Máy trạng thái hữu hạn của Trùm vận hành tuần hoàn qua các trạng thái: ENTERING (xuất hiện gây chấn động máy quay 1,4 giây) -> IDLE (di chuyển lượn vòng chiến thuật duy trì cự ly 120 - 210 px) -> lựa chọn ngẫu nhiên theo xác suất giữa ba tuyệt kỹ gồm RING_SHOT (xác suất 38%, phóng 16 viên đạn năng lượng tỏa tròn 360 độ), CHARGE_TELEGRAPH chuyển tiếp sang CHARGE (xác suất 38%, hiển thị tia ngắm đỏ dài 700 px cảnh báo trước 1,0 giây rồi lao húc vận tốc 600 px/s trong 0,38 giây) và SUMMON (xác suất 24%, triệu hồi 4 lính tinh nhuệ quanh thân bán kính 110 px). Ngay khi máu Trùm giảm xuống ngưỡng từ 50.000 HP trở xuống, phương thức _trigger_phase_2 lập tức kích hoạt Pha 2 Cuồng Nộ: tăng 35% tốc độ di chuyển, rút ngắn 35% thời gian nghỉ giữa hai chiêu, tăng vận tốc lao húc lên 720 px/s, tăng số lượng đệ tử triệu hồi lên 6 con và bắn liên tiếp hai vòng đạn 20 viên lệch pha góc sau 0,22 giây.

![Lưu đồ luồng trạng thái chiến dịch bảy đợt đấu từ khởi tạo đến kết thúc](img/so_do_3_vong_lap_chien_dich.png)

*Hình 2.3: Lưu đồ luồng trạng thái chiến dịch bảy đợt đấu kết hợp bốc lõi nâng cấp và cửa hàng sáu ô.*

![Mô hình máy trạng thái hữu hạn bảy trạng thái của Trùm Cuối Sứ Giả Khe Nứt](img/so_do_4_fsm_trum_cuoi.png)

*Hình 2.4: Mô hình máy trạng thái hữu hạn FSM điều phối bảy trạng thái và Pha 2 Cuồng Nộ của Trùm Cuối Sứ Giả Khe Nứt.*

### 2.3.3. Thiết kế không gian bản đồ cầu song sinh thái và kho lưu trữ tái sử dụng thực thể

Không gian chiến đấu trong tệp arena.gd (kích thước vùng di chuyển hợp lệ 1560x960 điểm ảnh nằm trên cây cầu bắc ngang vực thẳm sương mù 3200x2200 điểm ảnh) được kiến tạo hoàn toàn bằng thuật toán đồ họa thủ tục hai chiều lấy cảm hứng trực tiếp từ hai bản đồ biểu tượng Cầu Linh Hoa (Spirit Blossom) và Cầu Tiến Bộ (Bridge of Progress):

- Nửa phía Tây cây cầu mang sắc thái Đá Tím Chạng Vạng với các mạch linh khí xanh lam phát sáng nhịp nhàng theo hàm lượng giác thời gian, hai hốc bụi cỏ chiến thuật, tán hoa anh đào hồng rực và những chiếc đèn lồng đá cổ ngữ ấm áp.
- Nửa phía Đông cây cầu chuyển mượt qua mười hai dải sắc độ sang thảm Đá Rêu Lục Bảo kết hợp đường mạch đồng thau Hextech và hệ thống bốn cột đèn đường công nghiệp tỏa quầng sáng vàng dịu.
- Chính giữa cây cầu là Quảng Trường Cổ Ngữ hình tròn bán kính 255 điểm ảnh chia tám nan hoa đối xứng, bao quanh Lõi Năng Lượng Trung Tâm bởi bốn trụ thu lôi nối cáp quang năng và bốn nắp cống đồng thau đặc trưng, phía dưới chân cầu là ba ngọn thác nước tung bọt trắng xóa đổ thẳng xuống vực thẳm.

Để bảo đảm hiệu năng ổn định tuyệt đối trên mặt cầu giàu chi tiết đó, mô-đun object_pool.gd khởi tạo trước (Prewarm) hàng loạt bản sao đạn người chơi, đạn quái vật, bốn chủng loại lính và đồng vàng rơi ngay từ đầu trận. Khi một viên đạn bay hết tầm hoặc một con lính bị hạ gục, thực thể không bị hủy khỏi bộ nhớ mà chỉ ẩn hiển thị, tắt khung va chạm an toàn qua cơ chế hoãn cuối chu kỳ vật lý (set_deferred) và đưa về hàng đợi rảnh để tái cấp phát tức thì trong vi giây cho đợt sinh tiếp theo.

## 2.4. Thiết kế hệ thống phúc lợi, mười hai lõi nâng cấp, cửa hàng sáu ô và giao diện chuẩn đấu trường

### 2.4.1. Phân hệ bảy phúc lợi đầu trận và mười hai lõi nâng cấp ba bậc phẩm chất

Nhằm đảm bảo không có hai lượt chơi chiến dịch nào diễn ra giống hệt nhau, hệ thống tiến trình sức mạnh kết hợp hai tầng ngẫu nhiên có kiểm soát:

Tầng mở màn là phân hệ Bảy Phúc Lợi Khởi Đầu (bonus_manager.gd) được bốc ngẫu nhiên theo trọng số xác suất (weight) ngay sau khi chọn tướng trên giao diện lật thẻ định mệnh BonusRevealUI.tscn. Bảng dưới đây đặc tả đầy đủ thông số của cả bảy tệp tài nguyên Phúc lợi trong mã nguồn thực tế.

| Tệp tài nguyên Phúc lợi | Tên hiển thị | Trọng số | Hiệu ứng cơ chế áp dụng lên chiến dịch |
| :--- | :--- | :--- | :--- |
| bonus_1_lucky_ticket.tres | Vé May Mắn | 12.0 | Cộng +2 lượt Reroll Lõi miễn phí và +10% Tỉ lệ chí mạng khởi đầu |
| bonus_2_gold_bag.tres | Túi Tiền Khởi Nghiệp | 14.0 | Cộng ngay +100 Vàng đầu trận để mua trang bị sớm sau Đợt 1 |
| bonus_3_pioneer_core.tres | Lõi Tiên Phong | 8.0 | Mở rộng +1 ô Lõi (tối đa 4 Lõi), cộng +15% AD, +15% Tốc đánh và mở ngay 1 kỳ chọn Lõi Bạc đầu Đợt 1 |
| bonus_4_brave_heart.tres | Trái Tim Dũng Sĩ | 14.0 | Tăng +30% Máu tối đa, +2.0 HP/s hồi phục và hồi đầy sinh mệnh ngay lập tức |
| bonus_5_vip_customer.tres | Khách Quen Thương Hội | 12.0 | Giảm 15% giá mua mọi trang bị trong Cửa hàng và tặng kèm +35 Vàng |
| bonus_6_wave3_gift.tres | Quà Tiếp Tế Đợt 3 | 10.0 | Tự động kích hoạt khi vào Đợt 3: tặng +80 Vàng, +20% AD và 1 trang bị ngẫu nhiên vào túi đồ |
| bonus_7_bounty_hunter.tres | Thợ Săn Tiền Thưởng | 12.0 | Tăng +25% lượng Vàng rơi ra từ mọi quái vật trong suốt chiến dịch |

Tầng đột phá chiến thuật là phân hệ Mười Hai Lõi Nâng Cấp (augment_manager.gd) xuất hiện tại các mốc sau Đợt 1 (Bậc Bạc), sau Đợt 3 (Bậc Vàng) và sau Đợt 5 (Bậc Kim Cương):

| Bậc phẩm chất | Tên Lõi nâng cấp | Tệp tài nguyên và hiệu ứng đặc tả |
| :--- | :--- | :--- |
| Bậc Bạc (Silver) | Tay Bạc | aug_1_silver_hand.tres: Tăng +20% Sức mạnh công kích (AD) |
| Bậc Bạc (Silver) | Giày Thần Tốc | aug_2_swift_boots.tres: Tăng +15% Tốc độ di chuyển |
| Bậc Bạc (Silver) | Da Trâu | aug_3_thick_skin.tres: Tăng +25% Máu tối đa |
| Bậc Bạc (Silver) | Pháp Lực Dồi Dào | aug_4_abundant_mana.tres: Tăng +20% AP và +15 Điểm hồi kỹ năng |
| Bậc Vàng (Gold) | Giáp Gai | aug_5_thornmail.tres: Lắng nghe take_damage, phản lại 30 (+250% Giáp) sát thương xung quanh |
| Bậc Vàng (Gold) | Đạn Nảy | aug_6_ricochet.tres: Lắng nghe đòn đánh, cho phép đạn nảy thêm sang 1 kẻ địch gần kề |
| Bậc Vàng (Gold) | Xả Đạn Hàng Loạt | aug_7_multishot.tres: Mỗi phát bắn phóng kèm 2 tia đạn phụ lệch góc sang 2 bên (60% sát thương) |
| Bậc Vàng (Gold) | Hút Máu Cuồng Loạn | aug_8_frenzy_lifesteal.tres: Khi Máu dưới 30%, nhận +100% Tốc độ đánh và +20% Hút máu |
| Bậc Kim Cương (Prismatic) | Găng Bảo Thạch | aug_9_jeweled_gauntlet.tres: Tăng +20% Tỉ lệ chí mạng và +35% Sát thương chí mạng |
| Bậc Kim Cương (Prismatic) | Cú Đấm Thần Bí | aug_10_mystic_punch.tres: Mỗi phát bắn trúng đích giảm 0.3 giây hồi chiêu kỹ năng SPACE |
| Bậc Kim Cương (Prismatic) | Săn Đầu Người | aug_11_headhunter.tres: Mỗi 10 quái vật hạ gục cộng vĩnh viễn +2% AD và +2% Tốc độ đánh |
| Bậc Kim Cương (Prismatic) | Vũ Khí Siêu Nhiên | aug_12_supernatural.tres: Kích hoạt kỹ năng SPACE phóng loạt 8 tia đạn cường hóa tỏa tròn 360 độ |

### 2.4.2. Kinh tế học cửa hàng trang bị giữa đợt, công thức làm mới và quản lý túi đồ sáu ô

Sau mỗi đợt giao tranh từ Đợt 1 đến Đợt 6, người chơi bước vào Cửa hàng Trang bị (shop_manager.gd và shop_ui.gd) bày bán bốn món đồ ngẫu nhiên rút từ kho mười trang bị kinh điển chia làm ba bậc phẩm chất. Xác suất phân tầng xuất hiện trang bị thay đổi theo tiến trình đợt đấu: từ Đợt 1 đến Đợt 3 là 70% Thường và 30% Hiếm; từ Đợt 4 đến Đợt 5 là 40% Thường, 45% Hiếm và 15% Truyền Thuyết; tại Cửa hàng cuối sau Đợt 6 mở rộng lên 20% Thường, 50% Hiếm và 30% Truyền Thuyết.

| Bậc phẩm chất | Tên trang bị | Giá gốc | Thuộc tính chỉ số và nội tại đặc tả trong ItemData |
| :--- | :--- | :--- | :--- |
| Bậc Thường | Kiếm Dài | 30 Vàng | item_1_long_sword.tres: +10 Sức mạnh công kích (AD) |
| Bậc Thường | Dao Găm | 30 Vàng | item_2_dagger.tres: +12% Tốc độ đánh |
| Bậc Thường | Áo Choàng Tím | 35 Vàng | item_3_crit_cloak.tres: +10% Tỉ lệ chí mạng |
| Bậc Thường | Giày Nhanh Nhẹn | 30 Vàng | item_4_boots.tres: +10% Tốc độ di chuyển |
| Bậc Thường | Áo Vải | 30 Vàng | item_5_cloth_armor.tres: +5 Giáp bảo vệ |
| Bậc Hiếm | Huyết Kiếm | 80 Vàng | item_6_bloodthirster.tres: +15 AD và +10% Hút máu |
| Bậc Hiếm | Cung Xanh | 80 Vàng | item_7_last_whisper.tres: +12 AD; Mỗi đòn đánh thứ 3 gây thêm 45 sát thương |
| Bậc Hiếm | Đại Bác Liên Thanh | 90 Vàng | item_8_rapid_firecannon.tres: +20% Tốc độ đánh và +90 Tầm bắn xa |
| Bậc Truyền Thuyết | Vô Cực Kiếm | 160 Vàng | item_9_infinity_edge.tres: +30 AD và +50% Sát thương chí mạng |
| Bậc Truyền Thuyết | Cuồng Cung Runaan | 150 Vàng | item_10_runaans_hurricane.tres: +35% Tốc độ đánh; mỗi đòn bắn phóng kèm 1 tia đạn phụ |

Chi phí làm mới lại danh sách bốn mặt hàng trong đợt được kiểm soát bằng hàm bậc nhất chống lạm phát: Cost_reroll = 5 + 5 * n (với n là số lần đã làm mới trong cùng phiên cửa hàng đó; riêng sau Đợt 6 được nhân hệ số ưu đãi 0,5 và tối thiểu 2 Vàng). Túi đồ cá nhân (inventory.gd) giới hạn nghiêm ngặt tối đa 6 ô trang bị; khi túi đầy, người chơi có thể nhấp bán bất kỳ trang bị cũ nào để nhận lại chính xác 50% giá gốc đồng thời giải phóng ô trống cho trang bị bậc Truyền Thuyết cao cấp hơn.

### 2.4.3. Thiết kế giao diện thanh trạng thái đáy chuẩn đấu trường và bảng chọn tướng hộp kiểm

Hệ thống giao diện người dùng được thiết kế đồng bộ theo ngôn ngữ mỹ thuật kim loại vàng đồng Hextech trên nền xanh đen độ tương phản cao, nổi bật với ba cụm giao diện trọng tâm:

- Màn hình Chọn Chiến Binh Xuất Kích (CharacterSelect.tscn và character_select_ui.gd): Hiển thị song song bốn thẻ tướng lớn của Vayne, Xin Zhao, Garen và Lux kèm chân dung tách nền sắc nét, dòng ưu điểm màu xanh ngọc, dòng đánh đổi màu đỏ san hô, thông tin đầy đủ cả vũ khí lẫn ba chiêu thức Q, E, SPACE. Mỗi thẻ tích hợp điều khiển Hộp kiểm (CheckBox) cho phép người chơi nhấp chuột vào bất kỳ vị trí nào trên thẻ hoặc nhấn phím tắt 1, 2, 3, 4 để tích chọn duy nhất một vị tướng trước khi nhấn Enter xuất kích, kèm đầy đủ nút quay về Menu chính và nút Thoát trò chơi an toàn.
- Giao diện Chọn Lõi Nâng Cấp chuẩn Võ Đài (augment_ui.gd): Trình bày ba cột thẻ đứng khung viền kim loại kép đổi màu tự động theo bậc Bạc, Vàng hoặc Kim Cương lấp lánh, bên trong có huy hiệu tròn chứa biểu tượng lõi, các nhãn phân loại lối chơi (Tags) và đặc biệt có nút Đổi riêng lẻ nằm ngay bên dưới từng thẻ bên cạnh nút Đổi tất cả ở thanh đáy.
- Giao diện Thanh Trạng Thái Đáy chuẩn Liên Minh Huyền Thoại (hud.gd): Đặt cố định chính giữa cạnh dưới màn hình (rộng 870px, cao 118px) chia làm ba phân khu chuẩn mực: bên trái là bảng lưới hai cột cập nhật trực tiếp tám chỉ số chiến đấu (AD, Tốc đánh, AP, Chí mạng, Giáp, Hút máu, Điểm hồi chiêu, Tốc chạy) đặt cạnh khung chân dung tướng bo tròn; ở giữa là hàng bốn ô biểu tượng kỹ năng P - Q - E - SPACE hiển thị bộ đếm giây hồi chiêu độc lập theo thời gian thực kèm hiệu ứng phóng đại nhịp nhàng khi tung chiêu, đặt ngay phía trên thanh Máu xanh lục bảo có chỉ số hồi phục mỗi giây và thanh Trạng thái kỹ năng xanh lam; bên phải là khay lưới 3x2 hiển thị trực tiếp biểu tượng 6 món trang bị đang mặc cùng ô tổng số Vàng hiện có.

## 2.5. Kết luận Chương 2

Chương 2 đã hoàn thành phân tích và thiết kế chi tiết toàn bộ kiến trúc phần mềm, cấu trúc dữ liệu, hệ thống bốn vị tướng biểu tượng với đối tượng vũ khí rời, mười hai kỹ năng chủ động Q - E - SPACE, bốn chủng loại lính cùng Trùm Cuối Sứ Giả Khe Nứt 100.000 máu, bản đồ cầu song sinh thái và hệ thống giao diện Hextech đồng bộ. Sự kết hợp chặt chẽ giữa thiết kế hướng dữ liệu và kênh sự kiện trung tâm tạo điều kiện thuận lợi để chuyển sang giai đoạn hiện thực hóa mã nguồn, vận hành thực nghiệm và kiểm thử tự động trong Chương 3.

# CHƯƠNG 3: CÀI ĐẶT CHƯƠNG TRÌNH, THỰC NGHIỆM VÀ ĐÁNH GIÁ KẾT QUẢ

## 3.1. Môi trường triển khai, cấu trúc đóng gói thực thể và cài đặt mã nguồn trọng tâm

### 3.1.1. Cấu hình môi trường phát triển, thông số khung hình và ánh xạ phím điều khiển

Dự án ARAM Mayhem Campaign được phát triển và biên dịch trực tiếp trên công cụ Godot Engine phiên bản 4.7.2 Stable nền tảng Windows 64-bit, sử dụng bộ kết xuất đồ họa tương thích phần cứng rộng giúp trò chơi khởi chạy mượt mà trên mọi cấu hình máy tính phổ thông tại phòng thực hành mà không yêu cầu card đồ họa rời chuyên dụng.

#### 3.1.1.1. Thông số kỹ thuật cửa sổ hiển thị, phân lớp va chạm vật lý và vòng lặp thời gian

Trong tệp cấu hình trung tâm project.godot, độ phân giải khung nhìn gốc được ấn định ở mức 1280x720 điểm ảnh (tỷ lệ khung hình 16:9 chuẩn rộng) đi kèm chế độ co giãn khung hình canvas_items mở rộng linh hoạt (expand aspect), giúp toàn bộ chữ viết trên Thanh HUD Đáy và các thẻ Lõi nâng cấp luôn sắc nét ngay cả khi người chơi phóng toàn màn hình lên độ phân giải Full HD 1920x1080 hoặc 2K.

Hệ thống ánh xạ điều khiển đầu vào (InputMap) được thiết lập kết hợp giữa cấu hình tĩnh và cơ chế tự động đăng ký bổ sung trong hàm _ensure_subskill_input_actions của tệp player.gd: cụm phím W, A, S, D hoặc bốn phím mũi tên điều khiển di chuyển tám hướng chuẩn hóa vector độ dài đơn vị; phím Q kích hoạt Kỹ năng Phụ 1 (skill_q); phím E kích hoạt Kỹ năng Phụ 2 (skill_e); phím dài SPACE kích hoạt Kỹ năng Chính tối thượng (skill); các phím số 1, 2, 3, 4 và phím ENTER phục vụ thao tác chọn nhanh tướng hoặc xác nhận chuyển đợt; phím ESCAPE cho phép quay lại Menu hoặc thoát an toàn ở mọi giao diện. Về phân lớp vật lý hai chiều, thực thể người chơi, thực thể quái vật và các luồng đạn đạo được phân tách rạch ròi theo mặt nạ va chạm (Collision Layer và Collision Mask), kết hợp giới hạn biên tọa độ kẹp chặt trong vùng an toàn [-755, +755] theo trục hoành và [-455, +455] theo trục tung để đảm bảo mọi thực thể luôn nằm gọn trên mặt sàn Cầu Đấu Trường.

#### 3.1.1.2. Giải thuật tiền xử lý tách nền lan truyền theo biên cho tài nguyên hình ảnh hai chiều

Để xây dựng bộ nhận diện hình ảnh đồng bộ chuẩn phong cách Liên Minh Huyền Thoại cho cả bốn vị tướng (lol_ad_marksman.png, lol_bruiser.png, lol_tank.png, lol_mage_ap.png), bốn đối tượng vũ khí rời (weapon_ad_crossbow.png, weapon_bruiser_sword.png, weapon_tank_axe.png, weapon_mage_staff.png), bốn chủng loại lính và Trùm Sứ Giả Khe Nứt (lol_rift_herald_boss.png), đồ án xây dựng kịch bản tiền xử lý ảnh tự động chạy bằng trình thông dịch dòng lệnh của Godot. Kịch bản áp dụng giải thuật duyệt theo chiều rộng (BFS Flood-Fill) xuất phát từ toàn bộ các điểm ảnh rìa biên ngoài của khung ảnh gốc:

- Bước 1: Chuyển đổi ma trận điểm ảnh đầu vào sang không gian màu bốn kênh RGBA 8-bit và lấy mẫu chuẩn hóa kích thước trung gian.
- Bước 2: Khởi tạo hàng đợi duyệt lan truyền từ bốn cạnh biên hình chữ nhật; mọi điểm ảnh láng giềng bốn hướng thỏa mãn ngưỡng độ sáng nền trắng (R > 0.89, G > 0.89, B > 0.89) sẽ được chuyển kênh độ đục Alpha về 0.0 hoàn toàn trong suốt, trong khi toàn bộ các chi tiết màu trắng bạc nằm bên trong đường viền đen khép kín của áo choàng Lux, giáp vai Garen hay mũi thương Xin Zhao được bảo toàn nguyên vẹn một trăm phần trăm.
- Bước 3: Áp dụng bộ lọc làm dịu biên chuyển tiếp một điểm ảnh tại vùng giáp ranh giữa đường viền nhân vật và vùng trong suốt để khử hiện tượng răng cưa quang học.
- Bước 4: Tự động cắt sát khung bao vùng điểm ảnh hữu ích (get_used_rect), đặt chính tâm vào khung vuông có khoảng đệm an toàn 5% và nội suy Lanczos chất lượng cao về kích thước chuẩn 160x160 điểm ảnh cho tướng/vũ khí và 256x256 điểm ảnh cho Trùm Cuối.

### 3.1.2. Cài đặt mã nguồn GDScript tiêu biểu cho các mô-đun cốt lõi và bộ tổng hợp âm thanh số

#### 3.1.2.1. Hiện thực hóa bộ tổng hợp chỉ số khóa nguồn và bộ điều phối ba kỹ năng chủ động

Mô-đun player_stats.gd hiện thực hóa cơ chế tính toán chỉ số hai tầng có chốt chặn giới hạn biên an toàn, đảm bảo việc gắn hoặc gỡ bất kỳ trang bị, lõi nâng cấp hay bùa lợi kỹ năng nào theo định danh nguồn đều giữ nguyên độ chính xác tuyệt đối.

```gdscript
# player_stats.gd - Tổng hợp chỉ số động hai tầng và thu hồi theo khóa nguồn
func get_stat(stat_type: StatModifier.StatType) -> float:
    var base_val: float = float(base_stats.get(stat_type, 0.0))
    var sum_add: float = 0.0
    var sum_mult: float = 0.0
    for entry in _modifiers:
        if entry["stat"] == stat_type:
            sum_add += float(entry["add"])
            sum_mult += float(entry["mult"])
    var final_val: float = (base_val + sum_add) * maxf(0.1, 1.0 + sum_mult)
    if stat_type == StatModifier.StatType.CRIT_CHANCE:
        return clampf(final_val, 0.0, 1.0)
    if stat_type == StatModifier.StatType.LIFESTEAL:
        return clampf(final_val, 0.0, 0.85)
    return final_val

func remove_modifiers_from(source: Variant) -> void:
    var affected: Dictionary = {}
    var remaining: Array[Dictionary] = []
    for entry in _modifiers:
        if typeof(entry["source"]) == typeof(source) and entry["source"] == source:
            affected[entry["stat"]] = true
        else:
            remaining.append(entry)
    _modifiers = remaining
    for stat_key in affected.keys():
        stats_changed.emit(int(stat_key))
```

Bên cạnh hệ thống chỉ số, mô-đun player_skill.gd được cài đặt như một nút thành phần con trực thuộc thực thể Player, quản lý đồng thời ba chu trình đếm ngược thời gian thực độc lập là cooldown_q_remaining, cooldown_e_remaining và cooldown_remaining trong hàm _process(delta). Mỗi khi một phím kỹ năng tương ứng được nhấn, hàm try_cast_q(), try_cast_e() hoặc try_cast() kiểm tra điều kiện sẵn sàng, truy xuất chỉ số ABILITY_HASTE hiện hành từ PlayerStats để tính tổng thời gian hồi chiêu thực tế, phát tín hiệu cập nhật ngay lập tức tới giao diện HUD để bắt đầu đếm ngược hiển thị giây lẻ một chữ số thập phân, sau đó thực thi nhánh logic chiêu thức theo định danh chuỗi và phát thông điệp skill_cast lên kênh sự kiện trung tâm.

```gdscript
# player_skill.gd - Cơ chế kích hoạt độc lập ba khe hồi chiêu theo Ability Haste
func try_cast_q() -> bool:
    if cooldown_q_remaining > 0.0 or player == null:
        return false
    var haste: float = _get_haste()
    current_q_total_cooldown = base_q_cooldown / maxf(0.2, 1.0 + haste / 100.0)
    cooldown_q_remaining = current_q_total_cooldown
    cooldown_q_updated.emit(cooldown_q_remaining, current_q_total_cooldown)
    _execute_skill_q()
    CombatEvents.skill_cast.emit(skill_q_id)
    return true
```

Song song với sát thương và khống chế, mọi kỹ năng đều được lập trình hiệu ứng thị giác động trực tiếp bằng các đối tượng hình học Line2D và bộ nội suy Tween tự giải phóng bộ nhớ sau 0,18 đến 0,45 giây: vệt tên bạc sắc lạnh khi Vayne nhào lộn, luồng thương vàng rực khi Xin Zhao tung tam kích, vòng xoáy kiếm vàng quay tròn tốc độ 16 rad/s bám theo Garen suốt 3,0 giây chiêu Phán Quyết, cột đại kiếm ánh sáng giáng thẳng từ độ cao 260 điểm ảnh xuống đỉnh đầu mục tiêu trong chiêu Công Lý Demacia, hay luồng đại pháo quang năng rộng 28 điểm ảnh dài 520 điểm ảnh xuyên suốt màn hình trong chiêu Cầu Vồng Tối Thượng của Lux.

Để điều phối hành vi của Trùm Cuối Sứ Giả Khe Nứt ở Đợt 7, tệp final_boss.gd triển khai máy trạng thái hữu hạn bảy trạng thái cùng cơ chế chuyển sang Pha 2 Cuồng Nộ ngay khi lượng máu giảm xuống từ 50% trở xuống:

```gdscript
# final_boss.gd - Máy trạng thái hữu hạn (FSM) và kích hoạt Pha 2 Cuồng Nộ
func _pick_next_action() -> void:
    var roll: float = randf()
    if roll < 0.38:
        _enter_state(BossState.RING_SHOT)
    elif roll < 0.76:
        _enter_state(BossState.CHARGE_TELEGRAPH)
    else:
        _enter_state(BossState.SUMMON)

func take_damage(amount: float, is_crit: bool = false) -> void:
    if is_dead:
        return
    current_hp = maxf(0.0, current_hp - amount)
    CombatEvents.hit.emit(self, amount, is_crit)
    CombatEvents.boss_hp_changed.emit(current_hp, max_hp, is_phase_2)
    if not is_phase_2 and current_hp <= max_hp * 0.5:
        _trigger_phase_2()
    if current_hp <= 0.0:
        die()
```

#### 3.1.2.2. Hiện thực hóa tám kênh âm thanh điều chế xung mã tám bit không phụ thuộc tệp ngoài

Trong tệp audio_manager.gd, ngay tại thời điểm khởi động ứng dụng, hệ thống tự động tạo tám luồng dữ liệu AudioStreamWAV định dạng FORMAT_8_BITS ở tần số mẫu 22.050 Hz và phân phối vào bể tám bộ phát AudioStreamPlayer (POOL_SIZE = 8) chạy luân phiên không nghẽn kênh.

| Mã hiệu ứng âm thanh | Phương thức kích hoạt | Thuật toán tạo sóng điều chế xung mã PCM trong audio_manager.gd | Thời lượng mẫu |
| :--- | :--- | :--- | :--- |
| Tiếng khai hỏa vũ khí | play_shoot() | Sóng vuông trượt tần số tuyến tính từ 650 Hz xuống 180 Hz nhân đường bao tắt dần | 0,08 giây |
| Tiếng đạn chạm mục tiêu | play_hit() | Tổ hợp nhiễu trắng ngẫu nhiên biên độ ngắn mô phỏng va chạm vật lý đanh gọn | 0,05 giây |
| Tiếng đòn đánh chí mạng | play_crit() | Chuỗi ba nốt hợp âm tăng tiến tần số 587,33 Hz - 880,0 Hz - 1174,66 Hz sắc nét | 0,12 giây |
| Tiếng hạ gục kẻ địch | play_kill() | Sóng hình sin trượt tần số xuống thấp từ 240 Hz về 60 Hz phản hồi dứt khoát | 0,15 giây |
| Tiếng thu thập vàng | play_gold() | Hai nốt cao tần nối tiếp 987,77 Hz và 1318,51 Hz tạo âm vang kim loại trong trẻo | 0,10 giây |
| Tiếng giao dịch cửa hàng | play_buy() | Chuỗi bốn nốt hợp âm trưởng 523,25 - 659,25 - 783,99 - 1046,50 Hz báo mua thành công | 0,16 giây |
| Tiếng còi cảnh báo Trùm | play_boss_siren() | Sóng vuông điều chế biên độ tần số kép 320 Hz - 680 Hz hai chu kỳ tạo khẩn cấp | 0,65 giây |
| Tiếng nổ hủy diệt Trùm | play_explosion() | Nhiễu trắng qua bộ lọc thông thấp tích hợp suy giảm chậm tạo tiếng nổ rền vang | 0,55 giây |

```gdscript
# audio_manager.gd - Bộ tổng hợp sóng âm thanh số PCM 8-bit nội sinh
func _gen_sweep_sound(start_freq: float, end_freq: float, duration: float, volume: float = 0.8, wave_type: int = 0) -> AudioStreamWAV:
    var sample_rate: int = 22050
    var total_samples: int = int(duration * sample_rate)
    var data := PackedByteArray()
    data.resize(total_samples)
    var phase: float = 0.0
    for i in range(total_samples):
        var t: float = float(i) / float(total_samples)
        var freq: float = lerpf(start_freq, end_freq, t)
        phase = fmod(phase + 2.0 * PI * freq / float(sample_rate), 2.0 * PI)
        var sample: float = (1.0 if phase < PI else -1.0) if wave_type == 0 else sin(phase)
        data[i] = clampi(int(128.0 + sample * (1.0 - t) * volume * 120.0), 0, 255)
    var wav := AudioStreamWAV.new()
    wav.format = AudioStreamWAV.FORMAT_8_BITS
    wav.mix_rate = sample_rate
    wav.data = data
    return wav
```

## 3.2. Kịch bản thực nghiệm vận hành chi tiết qua mười ba giao diện và trạng thái thực tế

Để kiểm chứng toàn diện luồng nghiệp vụ và chất lượng hiển thị trực quan của sản phẩm, quá trình thực nghiệm được tiến hành xuyên suốt một chiến dịch hoàn chỉnh từ lúc khởi chạy ứng dụng cho tới khi hạ gục Trùm Cuối, được ghi nhận qua mười ba hình ảnh minh họa thực tế dưới đây.

### 3.2.1. Thực nghiệm giai đoạn khởi tạo chiến dịch, chọn tướng hộp kiểm và mở phúc lợi đầu trận

Bước 1 - Khởi động giao diện Menu Chính (MainMenu.tscn): Khi mở chương trình, hệ thống hiển thị ngay màn hình chào mừng mang phong cách đấu trường cổ ngữ với tiêu đề lớn nổi bật, huy hiệu ghi nhận kỷ lục điểm số cao nhất từ các phiên chơi trước được nạp lên từ tệp highscore.cfg, khung hướng dẫn tóm tắt tổ hợp phím điều khiển di chuyển cùng ba kỹ năng Q, E, SPACE và cụm các nút chức năng gồm Bắt Đầu Chiến Dịch, Hướng Dẫn Chiến Đấu và nút Thoát Trò Chơi an toàn.

![Giao diện Menu Chính khởi đầu chiến dịch](img/hinh_1_menu_chinh.png)

*Hình 3.1: Giao diện Menu Chính của trò chơi hiển thị kỷ lục điểm cao nhất và các nút điều hướng chiến dịch.*

Bước 2 - Lựa chọn vị tướng xuất kích bằng Hộp kiểm trực quan (CharacterSelect.tscn): Khi nhấn bắt đầu, người chơi được chuyển tới màn hình chọn chiến binh gồm bốn thẻ thông tin song song tương ứng với Vayne - Xạ Thủ (AD), Xin Zhao - Đấu Sĩ, Garen - Đỡ Đòn (Tank) và Lux - Pháp Sư (AP). Trên mỗi thẻ thể hiện rõ hình ảnh đại diện tách nền của vị tướng, dòng chỉ số ưu thế màu xanh lá, dòng đánh đổi màu đỏ, tên đối tượng vũ khí rời và mô tả tóm tắt cả ba chiêu thức Q, E, SPACE. Khi người chơi nhấp chuột vào thẻ hoặc tích vào ô Hộp kiểm (CheckBox) bên dưới, thẻ được chọn lập tức sáng viền màu đặc trưng của tướng và tự động bỏ dấu tích ở cả ba thẻ còn lại, đồng thời cập nhật nhãn nút chính bên dưới thành Xuất Kích Với Tướng tương ứng.

![Màn hình Chọn Chiến Binh với bốn vị tướng biểu tượng](img/hinh_2_chon_nhan_vat.png)

*Hình 3.2: Giao diện Chọn Chiến Binh tích hợp Hộp kiểm cho bốn vị tướng Vayne, Xin Zhao, Garen và Lux.*

Bước 3 - Lật mở thẻ Phúc lợi khởi đầu ngẫu nhiên (BonusRevealUI.tscn): Ngay sau khi xác nhận tướng, hệ thống kích hoạt nghi thức lật thẻ định mệnh đầu trận để trao tặng ngẫu nhiên một trong bảy Phúc lợi chiến dịch (chẳng hạn Túi Tiền Khởi Đầu cộng ngay 100 Vàng hoặc Trái Tim Dũng Sĩ tăng 30% Máu tối đa), tạo lợi thế chiến thuật riêng biệt ngay trước khi bước vào Đợt 1.

![Giao diện Lật Thẻ Phúc lợi ngẫu nhiên đầu trận](img/hinh_3_phuc_loi_dau_tran.png)

*Hình 3.3: Hoạt ảnh mở thẻ Phúc lợi khởi đầu định hình lợi thế kinh tế và chỉ số ngay đầu chiến dịch.*

### 3.2.2. Thực nghiệm tác chiến bốn vị tướng, bộ kỹ năng Q E SPACE và bản đồ cầu song sinh thái

Bước 4 - Khảo sát tổng thể Bản đồ Cầu Đấu Trường Song Sinh Thái và Thanh HUD Đáy (Game.tscn): Khi bước vào Đợt 1, nhân vật xuất hiện tại tâm Quảng Trường Cổ Ngữ nằm giữa cây cầu nối hai vùng sinh thái Đá Tím Linh Hoa bên trái và Đá Rêu Lục Bảo bên phải, xung quanh là các hốc bụi cỏ, đèn lồng đá, nắp cống đồng thau, trụ thu lôi năng lượng và ba ngọn thác đổ xuống vực sương mù. Ở chính giữa cạnh dưới màn hình là Thanh HUD Đáy chuẩn Liên Minh Huyền Thoại hiển thị rõ nét bảng tám chỉ số hai cột, khung chân dung tướng, bốn ô kỹ năng P - Q - E - SPACE, thanh máu xanh lá cây và khay sáu ô trang bị kèm lượng vàng hiện tại.

![Không gian Bản đồ Cầu Đấu Trường và Thanh HUD Đáy chuẩn MOBA](img/hinh_4_ban_do_va_hud_lol.png)

*Hình 3.4: Toàn cảnh Bản đồ Cầu Đấu Trường song sinh thái và bố cục Thanh HUD Đáy chuẩn Liên Minh Huyền Thoại.*

Bước 5 - Thực nghiệm cơ chế chiến đấu tầm xa của Vayne Xạ Thủ cùng Nỏ Bạc Bóng Đêm: Khi xuất kích với Vayne, đối tượng vũ khí rời Nỏ Bạc tự động xoay ngắm và bắn liên thanh ở cự ly xa 360 điểm ảnh vào bầy Lính Đánh Gần Đội Đỏ và Lính Pháp Sư. Người chơi kết hợp nhấn phím Q để nhào lộn né đạn kèm phóng Mũi Tên Bạc theo phần trăm máu tối đa, nhấn phím E Kết Án bắn văng quái vật áp sát vào tường cầu gây làm choáng và bật phím SPACE Giờ Khắc Cuối Cùng để bùng nổ tốc độ đánh.

![Thực nghiệm tướng Vayne Xạ Thủ sử dụng Nỏ Bạc và bộ kỹ năng Q E SPACE](img/hinh_5_vayne_xa_thu_chien_dau.png)

*Hình 3.5: Vayne Xạ Thủ vận hành đối tượng Nỏ Bạc tầm xa kết hợp kỹ năng Nhào Lộn Q và Kết Án E.*

Bước 6 - Thực nghiệm cơ chế đột kích cận chiến của Xin Zhao Đấu Sĩ cùng Trường Thương Tể Tướng: Khi chọn Xin Zhao, nhân vật cầm cây Trường Thương rời bên hông, thực hiện chuỗi liên hoàn chuẩn mực bằng cách nhấn phím E Can Trường lao thẳng vào cụm Lính Xe Pháo làm chậm diện rộng và tăng tốc đánh, tiếp nối bằng phím Q Liên Hoàn Tam Kích hất tung mục tiêu đồng thời giảm hồi chiêu, rồi kích hoạt phím SPACE Bán Nguyệt Thương quét văng toàn bộ vòng vây và hút máu mạnh mẽ.

![Thực nghiệm tướng Xin Zhao Đấu Sĩ sử dụng Trường Thương và Bán Nguyệt Thương](img/hinh_6_xinzhao_dau_si_chien_dau.png)

*Hình 3.6: Xin Zhao Đấu Sĩ đột kích giữa đội hình lính với Trường Thương rời và tuyệt kỹ Bán Nguyệt Thương.*

Bước 7 - Thực nghiệm cơ chế càn quét của Garen Đỡ Đòn và dồn sát thương quang năng của Lux Pháp Sư: Với Garen cầm Đại Kiếm Demacia, người chơi bật Q tăng tốc bổ kiếm gây câm lặng rồi kích hoạt E Phán Quyết tạo vòng xoay đại kiếm vàng rực nghiền nát bầy lính xung quanh và kết thúc bằng Đại Kiếm Ánh Sáng từ kỹ năng SPACE. Trong khi đó, với Lux cầm Trượng Ánh Sáng (như minh họa thực tế ở hình dưới), người chơi bắn Q Khóa Ánh Sáng trói chân kép hai mục tiêu, ném E Quả Cầu Ánh Sáng làm chậm phát nổ diện rộng và khai hỏa tia laser Cầu Vồng Tối Thượng dài 520 điểm ảnh xuyên thủng toàn bộ hàng ngũ địch.

![Thực nghiệm tướng Lux khai hỏa bộ kỹ năng Khóa Ánh Sáng, Quả Cầu Ánh Sáng và đại pháo Cầu Vồng Tối Thượng](img/hinh_7_garen_va_lux_ky_nang.png)

*Hình 3.7: Minh họa thực tế Lux Pháp Sư khai hỏa đồng thời Quả Cầu Ánh Sáng và tia đại pháo Cầu Vồng Tối Thượng xuyên hàng ngũ địch.*

### 3.2.3. Thực nghiệm chu trình nâng cấp thẻ lõi ba bậc và giao dịch cửa hàng trang bị sáu ô

Bước 8 - Lựa chọn Thẻ Lõi Nâng Cấp Bậc Bạc và Bậc Vàng (AugmentUI.tscn): Kết thúc Đợt 1 và Đợt 3, màn chơi tạm dừng để hiển thị ba cột thẻ Lõi nâng cấp khung kim loại kép kèm các nhãn phân loại trực quan. Người chơi có thể sử dụng nút làm mới nằm ngay dưới chân từng thẻ riêng lẻ để tìm kiếm đúng lõi phù hợp với chất tướng (như Pháp Lực Dồi Dào cho Lux hoặc Xả Đạn Hàng Loạt cho Vayne) trước khi nhấp chọn thẻ.

![Giao diện Chọn Lõi Nâng cấp phong cách Võ Đài với nút đổi riêng từng thẻ](img/hinh_8_chon_loi_bac_vang.png)

*Hình 3.8: Giao diện ba cột Thẻ Lõi Nâng Cấp tích hợp nhãn phân loại lối chơi và nút làm mới riêng dưới từng thẻ.*

Bước 9 - Đột phá sức mạnh với Thẻ Lõi Bậc Kim Cương sau Đợt 5: Vượt qua Đợt 5 khốc liệt, giao diện Lõi nâng cấp chuyển sang khung viền tím hồng lấp lánh của Bậc Kim Cương (Prismatic Augment), mang tới các hiệu ứng thay đổi hoàn toàn nhịp độ tung chiêu như Cú Đấm Thần Bí rút ngắn 0,3 giây hồi chiêu cả ba phím Q, E, SPACE trên mỗi đòn trúng đích hoặc Vũ Khí Siêu Nhiên bắn vòng tám tia đạn mỗi lần tung chiêu.

![Giao diện Thẻ Lõi Bậc Kim Cương Prismatic sau Đợt 5](img/hinh_9_chon_loi_kim_cuong.png)

*Hình 3.9: Hệ thống Thẻ Lõi Bậc Kim Cương xuất hiện sau Đợt 5 tạo bước đột phá sức mạnh trước thềm đấu Trùm.*

Bước 10 - Mua sắm tối ưu hóa chỉ số tại Cửa Hàng Trang Bị và Túi Đồ 6 Ô (ShopUI.tscn): Ngay sau mỗi kỳ chọn Lõi hoặc kết thúc đợt chẵn, giao diện Cửa hàng mở ra bốn kệ hàng ngẫu nhiên có phân màu theo bậc phẩm chất Thường, Hiếm và Truyền Thuyết. Mọi thao tác mua trang bị mới hoặc bán lại trang bị cũ hoàn 50% vàng đều cập nhật tức thì vào cả khay 6 ô trong cửa hàng lẫn khay lưới 3x2 trên Thanh HUD Đáy và bảng tám chỉ số chiến đấu.

![Giao diện Cửa hàng Trang bị giữa đợt và quản lý Túi đồ 6 Ô](img/hinh_10_cua_hang_trang_bi_6_o.png)

*Hình 3.10: Giao diện Cửa hàng kinh tế giữa đợt với bốn mặt hàng ngẫu nhiên, nút làm mới và Túi đồ 6 ô.*

### 3.2.4. Thực nghiệm đợt chuẩn bị nhân đôi vàng, đại chiến trùm cuối một trăm nghìn máu và tổng kết

Bước 11 - Bùng nổ kinh tế tại Đợt 6 Chuẩn Bị (Wave 6): Bước sang Đợt 6, biểu ngữ thông báo vàng rực xuất hiện trên màn hình báo hiệu chế độ nhân đôi lượng vàng rơi ra. Tốc độ sinh lính dày đặc bốn chủng loại kết hợp lượng máu vừa phải tạo nên màn dọn dẹp sảng khoái, giúp người chơi tích lũy hàng trăm vàng để hoàn tất sáu món trang bị Truyền Thuyết tại phiên Cửa hàng cuối giảm nửa giá làm mới.

![Giao tranh mật độ cao tại Đợt 6 Chuẩn bị nhân đôi lượng vàng](img/hinh_11_dot_chuan_bi_wave6.png)

*Hình 3.11: Đợt 6 Chuẩn bị với mật độ bốn chủng loại lính dày đặc và hiệu ứng nhân đôi thu nhập vàng.*

Bước 12 - Đại chiến Trùm Cuối Sứ Giả Khe Nứt 100.000 Máu tại Đợt 7 (FinalBoss.tscn): Khi bước vào Đợt 7, còi báo động vang lên, đồng hồ đếm ngược nhường chỗ cho thanh máu lớn BossHPBar hiển thị con số 100.000 / 100.000 trên đỉnh màn hình cùng thực thể Sứ Giả Khe Nứt khổng lồ ở tâm cầu. Người chơi phải liên tục vận dụng kỹ năng cơ động Q/E để né dải tia ngắm đỏ trước cú lao húc 720 px/s, luồn lách qua hai vòng đạn năng lượng kép khi Trùm chuyển sang Pha 2 Cuồng Nộ ở mốc dưới 50.000 máu và dồn toàn bộ hỏa lực kết liễu Trùm.

![Trận quyết chiến Trùm Cuối Sứ Giả Khe Nứt 100.000 máu tại Đợt 7](img/hinh_12_dai_chien_trum_su_gia.png)

*Hình 3.12: Trận đấu Trùm Cuối Sứ Giả Khe Nứt 100.000 máu với vệt ngắm cảnh báo lao húc và vòng đạn Pha 2.*

Bước 13 - Màn hình Tổng Kết Chiến Dịch và Ghi Nhận Kỷ Lục (ResultUI.tscn): Ngay khi Sứ Giả Khe Nứt phát nổ và bị hạ gục hoàn toàn, hệ thống chuyển sang màn hình Vinh danh Chiến thắng Chiến dịch, liệt kê minh bạch bảng phân rã điểm số (từ số lượng lính tiêu diệt, thời gian sinh tồn, máu còn lại, thưởng hạ Trùm +1.000 điểm và lượng vàng dư), đối chiếu xác lập Kỷ lục mới (High Score), đồng thời trưng bày trọn vẹn danh sách các Lõi nâng cấp và sáu món trang bị đã đồng hành cùng người chơi.

![Màn hình Tổng kết Chiến thắng Chiến dịch và lưu kỷ lục điểm cao](img/hinh_13_tong_ket_chien_dich.png)

*Hình 3.13: Giao diện Tổng kết Chiến thắng Chiến dịch hiển thị tổng điểm kỷ lục, bộ Lõi và 6 trang bị hoàn chỉnh.*

## 3.3. Kiểm thử tích hợp tự động, đánh giá hiệu năng và tổng kết thuận lợi khó khăn

### 3.3.1. Thiết kế bộ hai mươi lăm kịch bản kiểm thử tự động theo ba giai đoạn phát triển

Để đảm bảo mọi công thức tính toán chỉ số, luồng giao dịch kinh tế, máy trạng thái trùm cuối và cơ chế mười hai kỹ năng Q - E - SPACE vận hành chính xác tuyệt đối một trăm phần trăm sau mỗi lần nâng cấp tính năng, đồ án xây dựng ba bộ kịch bản kiểm thử tích hợp tự động chạy trực tiếp trên chế độ dòng lệnh không giao diện (Headless Mode) gồm TestPhase3.tscn (test_phase3.gd), TestPhase4.tscn (test_phase4.gd) và TestPhase5.tscn (test_phase5.gd). Kết quả thực thi toàn bộ 25 bài kiểm thử tự động được tổng hợp chi tiết trong bảng dưới đây.

| Bộ kịch bản kiểm thử | Mã bài kiểm thử và nội dung kiểm định tự động trong mã nguồn | Kỳ vọng đầu ra chuẩn | Kết quả thực tế |
| :--- | :--- | :--- | :--- |
| TestPhase3.tscn (8 bài) | Kiểm tra nạp đủ 10 tệp trang bị ItemData (.tres) và 12 tệp Lõi AugmentData (.tres) | Đủ 10/10 đồ và 12/12 lõi | ĐẠT (PASS) |
| TestPhase3.tscn (8 bài) | Kiểm tra công thức cộng/thu hồi chỉ số PlayerStats theo khóa nguồn khi mua và bán đồ | Thu hồi chính xác 100% | ĐẠT (PASS) |
| TestPhase3.tscn (8 bài) | Kiểm tra giới hạn cứng 6 ô của Inventory và hoàn tiền đúng 50% giá gốc vào CurrencyManager | Chặn ô thứ 7, hoàn 50% vàng | ĐẠT (PASS) |
| TestPhase3.tscn (8 bài) | Kiểm tra công thức tăng giá làm mới Cửa hàng (5 + 5n) và ưu đãi giảm 50% sau Đợt 6 | Tính đúng chuỗi chi phí | ĐẠT (PASS) |
| TestPhase3.tscn (8 bài) | Kiểm tra bốc Lõi theo đúng bậc Bạc/Vàng/Kim Cương không trùng lặp và kích hoạt AugmentEffect | Phân bậc chuẩn xác | ĐẠT (PASS) |
| TestPhase4.tscn (8 bài) | Kiểm định cấu hình Đợt 6 Chuẩn bị (is_prep_wave = true, thời lượng 35s, vàng nhân 2.0) | Khớp toàn bộ tham số | ĐẠT (PASS) |
| TestPhase4.tscn (8 bài) | Kiểm định cấu hình Đợt 7 Đấu Trùm (is_boss_wave = true, thời lượng 999s, hệ số 1.8) | Khớp toàn bộ tham số | ĐẠT (PASS) |
| TestPhase4.tscn (8 bài) | Kiểm định khởi tạo FinalBoss với đúng 100.000 HP, 8 gai bảo vệ và tia ngắm Telegraph | HP = 100.000 chuẩn xác | ĐẠT (PASS) |
| TestPhase4.tscn (8 bài) | Kiểm định FSM Trùm tự động chuyển sang Pha 2 Cuồng Nộ ngay khi máu xuống 45.000 / 100.000 | Cờ is_phase_2 = true | ĐẠT (PASS) |
| TestPhase4.tscn (8 bài) | Kiểm định Trùm tử trận phát tín hiệu boss_defeated và ghi nhận thưởng +1.000 điểm | Trạng thái DEAD chuẩn | ĐẠT (PASS) |
| TestPhase4.tscn (8 bài) | Kiểm định công thức ScoreManager và bộ tổng hợp 8 sóng âm PCM 8-bit trong AudioManager | Đúng 2.005 điểm & 8 âm WAV | ĐẠT (PASS) |
| TestPhase5.tscn (9 bài) | Kiểm định nạp đủ 4 tệp tướng .tres và 4 phân cảnh riêng PlayerAD, Bruiser, Tank, Mage | Đủ 4/4 tướng & 4/4 Scene | ĐẠT (PASS) |
| TestPhase5.tscn (9 bài) | Kiểm định nạp đủ 4 đối tượng WeaponData (Nỏ Bạc, Trường Thương, Đại Kiếm, Trượng Ánh Sáng) | Đủ 4/4 đối tượng vũ khí | ĐẠT (PASS) |
| TestPhase5.tscn (9 bài) | Kiểm định chỉ số gốc và tuyệt kỹ SPACE của Xin Zhao (+35% tốc chạy, tổng 28% hút máu) | Khớp đẳng thức dấu phẩy động | ĐẠT (PASS) |
| TestPhase5.tscn (9 bài) | Kiểm định chỉ số gốc của Garen (155 HP, 18 Giáp) và trạng thái giảm 50% sát thương nhận vào | Bật khiên giảm 50% chuẩn | ĐẠT (PASS) |
| TestPhase5.tscn (9 bài) | Kiểm định chỉ số Lux (35 AP, 20 Hồi chiêu, AoE 85px) và chuyển đổi Hộp kiểm CharacterSelect | Bỏ tích tự động 3 ô còn lại | ĐẠT (PASS) |
| TestPhase5.tscn (9 bài) | Kiểm định kích hoạt đồng bộ cả 3 kỹ năng try_cast_q(), try_cast_e(), try_cast() cho cả 4 tướng | 9/9 bài đạt chuẩn 100% | ĐẠT (PASS) |

Tổng hợp trên cả ba bộ kiểm thử tích hợp tự động, toàn bộ 25 / 25 bài kiểm thử đều vượt qua ở mức tuyệt đối 100% với mã thoát tiến trình bằng 0 và không phát sinh bất kỳ cảnh báo sai lệch tham chiếu nào.

### 3.3.2. Phân tích số liệu hiệu năng khung hình, tiêu thụ bộ nhớ và đánh giá ưu điểm hệ thống

Quá trình đo kiểm và đánh giá kiến trúc khi vận hành hệ thống trên máy tính cấu hình phổ thông (nền tảng Windows 64-bit, bộ kết xuất GL Compatibility OpenGL 3.3) cho thấy khả năng đáp ứng mượt mà trong toàn bộ chuỗi bảy đợt đấu:

- Tốc độ khung hình thực tế (Frame Rate): Nhờ kết hợp giải thuật quét mục tiêu định kỳ 0,08 giây (thay cho quét mọi khung hình), phép so sánh bình phương khoảng cách Euclid và bộ kết xuất hai chiều nhẹ, trò chơi duy trì nhịp độ khung hình ổn định hướng tới trần 60 FPS (ngân sách khung hình 16,67 ms) ngay cả trong cao trào Đợt 6 khi trên mặt Cầu Đấu Trường xuất hiện đồng thời hàng chục thực thể lính, đạn nảy và đồng vàng rơi.
- Quản lý bộ nhớ và vòng đời thực thể: Toàn bộ các thực thể phát sinh liên tục như đạn người chơi, đạn quái vật, bốn chủng loại lính và vật phẩm vàng rơi đều được cấp phát trước thông qua kho tái sử dụng object_pool.gd (khởi tạo sẵn 40 đạn người chơi, 25 đạn địch, 50 đồng vàng và 58 bản sao lính ngay khi vào màn chơi), giúp giữ đường tiêu thụ bộ nhớ ổn định và tránh hiện tượng khựng khung hình do thu gom rác bộ nhớ.
- Khả năng tự chủ âm thanh và mở rộng mô-đun: Kiến trúc tách rời hoàn toàn dữ liệu cấu hình .tres, phân cảnh tướng độc lập, đối tượng vũ khí rời và kênh sự kiện trung tâm cho phép mở rộng từ một kỹ năng lên hệ thống mười hai kỹ năng Q - E - SPACE của bốn vị tướng biểu tượng mà vẫn bảo toàn tính tương thích ngược 100% với toàn bộ hệ thống Lõi nâng cấp và Cửa hàng sẵn có.

### 3.3.3. Đánh giá thuận lợi và khó khăn trong quá trình phát triển

Qua quá trình phân tích thiết kế, lập trình thực thi và kiểm thử tự động toàn bộ dự án ARAM Mayhem Campaign, có thể tổng hợp khách quan những thuận lợi đạt được và các thách thức kỹ thuật đã vượt qua như sau:

- Về mặt thuận lợi: Nền tảng Godot Engine 4.7.2 hỗ trợ mạnh mẽ kiến trúc Scene-Node phân cấp và cơ chế đóng gói PackedScene, giúp việc tách biệt bốn phân cảnh tướng và bốn mô hình vũ khí rời diễn ra trực quan, linh hoạt. Ngôn ngữ GDScript 2.0 định kiểu tĩnh tích hợp sẵn các phép toán vector hai chiều, tín hiệu nội sinh và bộ nội suy Tween, kết hợp với khả năng chạy kiểm thử tự động trên dòng lệnh không giao diện giúp rút ngắn đáng kể chu kỳ kiểm chứng công thức toán học và cân bằng chỉ số.
- Về mặt khó khăn và thách thức kỹ thuật: Việc đồng bộ chính xác cơ chế gắn và gỡ biến đổi chỉ số từ nhiều nguồn đan xen (trang bị có thể bán lại, ba kỹ năng có thời lượng khác nhau và lõi nâng cấp vĩnh viễn) đòi hỏi phải thiết kế cơ chế khóa nguồn độc lập chặt chẽ trong PlayerStats và Inventory. Đồng thời, bài toán cân bằng độ khó tuyến tính qua bảy đợt đấu sao cho vừa đủ thử thách ở Đợt 5 vừa bùng nổ kinh tế ở Đợt 6 và kịch tính khi đối đầu Trùm Cuối 100.000 máu yêu cầu nhiều vòng tinh chỉnh tham số trong các tệp tài nguyên dữ liệu.

## 3.4. Kết luận Chương 3

Chương 3 đã trình bày tường minh môi trường cài đặt, trích đoạn mã nguồn GDScript tiêu biểu cho các mô-đun trọng tâm cùng bộ tổng hợp âm thanh số PCM 8-bit nội sinh tám kênh. Đồng thời, thông qua mười ba hình ảnh chụp thực tế xuyên suốt kịch bản thực nghiệm chiến dịch, kết quả vượt qua tuyệt đối 25/25 bài kiểm thử tích hợp tự động và đánh giá thuận lợi khó khăn, chương này đã khẳng định tính hoàn thiện, độ ổn định và chất lượng kỹ thuật của sản phẩm ARAM Mayhem Campaign.

# KẾT LUẬN ĐỀ TÀI

1. Tổng kết những kết quả đạt được theo năm trụ cột công nghệ

Đối chiếu với toàn bộ mục tiêu nghiên cứu đề ra ban đầu, đề tài Đồ án môn học Thiết kế và phát triển trò chơi hành động sinh tồn đấu trường ARAM Mayhem Campaign theo kiến trúc hướng dữ liệu trên nền tảng Godot Engine 4 đã hoàn thành trọn vẹn 100% các hạng mục yêu cầu trên năm trụ cột chuyên môn:

| Trụ cột đánh giá | Kết quả đạt được trong đồ án ARAM Mayhem Campaign |
| :--- | :--- |
| 1. Kiến trúc và Công nghệ | Xây dựng thành công kiến trúc bốn tầng chuẩn mực trên Godot Engine 4.7.2 kết hợp mô hình Hướng dữ liệu (33 tệp tài nguyên .tres thuộc các lớp CharacterData, WeaponData, BonusData, AugmentData, ItemData) và Kênh sự kiện trung tâm CombatEvents phi ghép nối. |
| 2. Dữ liệu và Thuật toán | Hiện thực hóa giải thuật tổng hợp chỉ số động hai tầng khóa nguồn độc lập, phép kiểm định hình học giải tích hai chiều (vùng quạt cận chiến, tia xuyên thấu), thuật toán tách đàn lính, máy trạng thái FSM bảy trạng thái của Trùm Cuối và tổng hợp sóng âm PCM 8-bit. |
| 3. Nghiệp vụ và Gameplay | Hoàn thiện chiến dịch bảy đợt đấu (năm đợt tăng tiến tuyến tính, Đợt 6 Chuẩn bị nhân đôi vàng, Đợt 7 Trùm 100.000 HP Pha 2 Cuồng Nộ), bốn vị tướng biểu tượng với bốn vũ khí rời và mười hai kỹ năng Q - E - SPACE, bảy phúc lợi, mười hai lõi ba bậc và cửa hàng mười trang bị với túi đồ sáu ô. |
| 4. Trải nghiệm UX/UI | Thiết kế đồng bộ bản đồ Cầu Đấu Trường song sinh thái cùng hệ thống giao diện Hextech: Màn hình Chọn tướng Hộp kiểm, Lật thẻ Phúc lợi, Thanh HUD Đáy chuẩn đấu trường, Cửa hàng và Thẻ Lõi có nút làm mới riêng từng thẻ. |
| 5. Quản trị và Vận hành | Triển khai trọn vẹn 25/25 kịch bản kiểm thử tích hợp tự động chạy ở chế độ dòng lệnh không giao diện đạt tỷ lệ 100%, hệ thống tính điểm lưu trữ kỷ lục bền vững vào highscore.cfg và cơ chế tái sử dụng thực thể Object Pool tối ưu hiệu năng. |

2. Hạn chế khách quan của đề tài

Bên cạnh những kết quả toàn diện đã đạt được, trong khuôn khổ thời gian của một học phần Đồ án môn học thực hiện độc lập, sản phẩm vẫn còn một số giới hạn nhất định:

- Chế độ chơi hiện tại tập trung tối ưu cho trải nghiệm chiến dịch một người chơi cục bộ trên máy tính cá nhân, chưa tích hợp cơ chế tổ đội hợp tác nhiều người chơi qua mạng nội bộ hoặc máy chủ trực tuyến.
- Số lượng vị tướng xuất kích trong phiên bản hiện hành dừng ở con số bốn đại diện tiêu biểu cho bốn vai trò kinh điển (Xạ Thủ, Đấu Sĩ, Đỡ Đòn, Pháp Sư) và chiến dịch kết thúc ở mốc bảy đợt đấu tiêu chuẩn.
- Hoạt ảnh của các đối tượng hình ảnh hai chiều chủ yếu khai thác phép biến đổi ma trận tỷ lệ, góc xoay mượt, hiệu ứng chớp sáng nội suy và vệt đa giác thủ tục thay vì chuỗi khung hình xương khớp đa lớp phức tạp.

3. Hướng phát triển và mở rộng trong tương lai

Nhờ nền tảng kiến trúc hướng dữ liệu và cơ chế tách rời phân cảnh thực thể đã được thiết kế bài bản ngay từ đầu, dự án ARAM Mayhem Campaign có tiềm năng mở rộng rất thuận lợi theo bốn định hướng tiếp theo:

- Mở rộng danh sách tướng và kho vũ khí rời lên quy mô từ mười hai đến hai mươi vị tướng (bổ sung thêm lớp Sát Thủ, Hỗ Trợ Chiến Thuật, Pháp Sư Đấu Sĩ) chỉ bằng cách thêm các tệp cấu hình CharacterData và WeaponData mới mà không cần viết lại khung điều khiển cốt lõi.
- Bổ sung Chế độ Vô tận (Endless Survival Mode) mở khóa sau khi người chơi đánh bại Trùm Sứ Giả Khe Nứt ở Đợt 7, kết hợp bảng xếp hạng trực tuyến lưu trữ thành tích theo từng vị tướng riêng biệt.
- Xây dựng hệ thống Ghép Trang Bị Thần Thoại khi người chơi sở hữu các cặp trang bị thành phần tương thích trong Túi đồ 6 ô cùng hệ thống cây ngọc bổ trợ tích lũy lâu dài giữa các lượt chơi.
- Đóng gói xuất bản đa nền tảng sang định dạng trình duyệt WebAssembly (HTML5) và thiết bị di động cảm ứng tích hợp cần điều khiển ảo trên màn hình.

# TÀI LIỆU THAM KHẢO

[1] Juan Linietsky, Ariel Manzur and Contributors, Godot Engine 4.x Official Documentation: 2D Physics, SceneTree Architecture, Custom Resources and GDScript Reference, Godot Foundation, 2025.

[2] Robert Nystrom, Game Programming Patterns: Decoupling Patterns, Event Queue, Object Pool, Component and Finite State Machine, Genever Benning Publishing, 2014.

[3] Ian Millington, Artificial Intelligence for Games, 3rd Edition, CRC Press, Taylor & Francis Group, 2019.

[4] Steve Rabin, Game AI Pro: Collected Wisdom of Game AI Professionals, AK Peters / CRC Press, 2017.

[5] Ernest Adams, Joris Dormans, Game Mechanics: Advanced Game Design (Systems, Internal Economy and Progression Balancing), New Riders Publishing, 2012.

[6] Christer Ericson, Real-Time Collision Detection: 2D/3D Geometric Primitives and Spatial Queries, Morgan Kaufmann Publishers, 2005.

[7] Trường Đại học Kinh doanh và Công nghệ Hà Nội, Tài liệu hướng dẫn thực hiện Đồ án môn học Phát triển Phần mềm và Trò chơi Máy tính, Khoa Công nghệ Thông tin, Hà Nội, 2025.

[8] Viện Công nghệ Kỹ thuật Quân sự MTA, Khung Chuẩn Báo Cáo Đồ Án Kỹ Thuật và Phát Triển Ứng Dụng (MTA Standard Project Report Framework), Hà Nội, 2026.
