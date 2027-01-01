# Forma3D · Thư viện mở rộng

[Mở thư viện trực tuyến](https://3dthuvien.mh39.online) hoặc dùng bản tải về bên dưới.

Để dùng bản cục bộ, tải [trình xem HTML](https://github.com/pmhieu39/3dthuvien/releases/download/viewer-glass-v1/Forma3D.html) và [dữ liệu tại GitHub](https://github.com/pmhieu39/3dthuvien). Đặt trình xem vào thư mục dữ liệu vừa tải. Khi sao chép trang, hãy giữ các thư mục ABO, BeMat, DoThi, KienTruc, MoPhong, MoRong và WeedsJS cạnh tệp HTML. Danh-muc-mo-rong.csv liệt kê phần mở rộng và từng phiên bản mô phỏng, không đếm lại toàn bộ thư viện cũ.

## Tìm và chỉnh mô hình

- **Cây cối → WeedsJS · 236** có 236 mẫu. Chọn Điều chỉnh để đổi tham số được mẫu hỗ trợ. Với Đỗ quyên lá lớn, mức Đầy đủ có 150.111 tam giác, Trung bình có 26.259. Với Sồi trưởng thành, có thể chỉnh tuổi, mùa và dáng tán. Khôi phục mẫu để trở về cây ban đầu.
- **Đường phố** có mặt đường, đèn, biển báo và đồ vật ngoài phố. **Nội thất** có bộ lọc theo nguồn và loại đồ. Có thể lăn chuột trên dải hình để xem tiếp.
- **Nội thất → Sách** có Alice ở xứ sở thần tiên với 12 chương tiếng Anh, 146 trang theo bố cục trên web. Nút chuyển trang có hiệu ứng lật. GLB lưu cặp trang đang mở.
- **Vật liệu** có 19 mẫu PBR. Chọn mặt phẳng hoặc hình cầu, chỉnh lặp, độ nổi và độ nhám. Mục tải 4 bản đồ gốc chứa màu, pháp tuyến, độ nhám và độ cao. Các ảnh 2K có cạnh dài 2.048 pixel. Bê tông Concrete034 có tỷ lệ gốc 2:1.
- **Mô phỏng** có 21 cảnh và 6 phiên bản bổ sung trong bộ chọn của các cảnh biển, hồ, bốn nguyên tố và đàn chim. Chọn WebGPU trên máy có hỗ trợ. Cảnh 3D nặng có thể cần thời gian biên dịch khi mở lần đầu. Mở toàn màn hình để điều khiển dễ hơn, nhấn Esc để thoát. Cảnh rừng có bốn mức chất lượng. Âm thanh không gian cần nhấn bật.
- **Tải cảnh HTML** giữ mã trình diễn và điều khiển. Mở lại tệp để chạy từ trạng thái ban đầu. Đồi núi và dung nham có nút xuất GLB tại thời điểm xem. Các liên kết **Nguồn mở rộng** mở trang riêng, gồm các thư viện, plugin theo phần mềm và dữ liệu VDB.

### Các điều khiển bổ sung

- Trong **Nội thất** và **Đường phố**, dùng bộ lọc chuyển động để tìm 66 mẫu có tổng cộng 84 đoạn chuyển động nhúng. Mở **Chuyển động gốc**, chọn đoạn rồi nhấn **Phát**. Kéo thanh thời gian để xem từng tư thế. Tải GLB gốc để giữ các đoạn chuyển động.

- **Nội thất → Sách → Mở sách PDF hoặc ảnh** mở một PDF hoặc nhiều ảnh trên thiết bị. Dùng phím mũi tên để lật trang. Chọn **Lưu trình đọc ngoại tuyến** để giữ trình đọc riêng.
- **Sinh vật → Đàn chim và cá** có thêm bản Đàn chim 3D WebGPU. Tăng dần số lượng để tìm mức phù hợp với GPU. Bản WebGL vẫn cho chọn chim hoặc cá.
- **Tay máy** hỗ trợ FABRIK, CCD và kết hợp. Chọn hai tay hoặc đổi giới hạn góc gập để xem sai số bám đích.
- **Khói và tia lửa** có vụ nổ, vệt khói và xoáy lửa. **Mây thể tích** có sáu kiểu mây. **Đồi núi và xói mòn** cho chỉnh dòng sông, xói mòn nhiệt và góc nghỉ.

- Trong **Đồi núi và xói mòn → Chế độ → Đường và sông**, chọn đồng cỏ, cao nguyên hoặc núi tuyết. Chỉnh mặt đường, bề rộng đường, bề rộng sông, cây, hạt giống và độ nét. **Tải GLB** lưu cả đường, cầu, sông và rừng dưới dạng các phần riêng. Trên điện thoại, chạm **Điều chỉnh** để mở lại bảng sau khi chuyển chế độ.
- Trong **Đồi núi và xói mòn**, bấm **Địa hình vô tận** ở phía trên trái để chuyển sang bộ sinh của ZyFou. Lần đầu khởi tạo có thể lâu khi dùng GPU yếu. Giữ W, A, S hoặc D để di chuyển, kéo để xoay và cuộn để thu phóng. GLB lưu địa hình quanh tâm với màu bề mặt. ZIP có thêm bản đồ độ cao và thông số JSON. Mặt nước động chỉ dùng trong trình xem.

- **Mây thể tích → Mở VDB** cho phép chọn sáu tệp mẫu từ OpenVDB hoặc đọc tệp cục bộ tối đa 160 MiB. Kéo để xoay, cuộn để thu phóng, chọn lớp dữ liệu và điều chỉnh mật độ, góc nắng, độ nét. Trình xem hiển thị mật độ đơn sắc, không mô phỏng màu lửa. **Tải VDB gốc** giữ nguyên dữ liệu mẫu. Khi dùng ngoại tuyến, hãy tải trước tệp cần xem. Dữ liệu Disney, JangaFX và CGHeven được cung cấp qua trang tác giả và có điều kiện sử dụng riêng.

- **Dung nham nguội dần** có chế độ hạt 3D và bề mặt liền. Chỉnh lưu lượng, tốc độ nguội, khuếch tán nhiệt và độ nhớt để quan sát dòng chảy. Chọn **Tạm dừng** rồi **Tải GLB** để lưu hình học tại một thời điểm. Nút **Dòng trên lưới** mở lại mô hình mặt đất cũ. Đây là mô phỏng minh họa của Forma3D có bước dự đoán và hiệu chỉnh áp suất, không phải bản chuyển mã bộ giải PCISPH của bkueng.

- **Đồi núi và xói mòn → Chế độ → Nước nông · GPU** chạy trên WebGL 2 với bộ đệm màu dấu phẩy động. Chế độ này chỉ xuất hiện nếu thiết bị hỗ trợ. Chỉnh lượng mưa, dòng sông, bốc hơi, ma sát, bồi tụ và số bước mô phỏng. Hai lớp màu thể hiện trầm tích và tốc độ nước tương đối, không dùng làm số liệu đo thực địa. **Tải GLB** lưu bề mặt và màu lớp đang chọn. Đây là bản tính dòng chảy theo độ chênh mặt nước của Forma3D. Tham khảo [Webgl-Erosion](https://github.com/lanlou123/Webgl-Erosion) và [threeErosion](https://github.com/bigbigbig2/threeErosion).

- **Khí quyển và mây cách điệu → Quỹ đạo 3D** dùng mô hình khí quyển Hillaire trên WebGPU. Bấm **Bay lên quỹ đạo** để chuyển từ gần mặt đất lên cao hoặc tự nhập độ cao theo km. Kéo chuột để xoay, cuộn để lên xuống. Có thể chỉnh góc nắng, tán xạ Rayleigh và Mie, độ nét và phơi sáng. Bề mặt hành tinh được sinh bằng thuật toán. Chọn **← Bầu trời** để trở về chế độ WebGL.

- **Va chạm vật rắn → Vật thể mềm** dùng Jolt Physics chạy ngoại tuyến. So sánh bóng cam không có áp suất và bóng lam áp suất 10.000 với bóng xanh lục ở giữa. Chỉnh áp suất, độ cao và trọng lực rồi quan sát biến dạng qua lưới. Bấm **Thả lại** để lặp thí nghiệm hoặc **← Vật rắn** để trở về Rapier.

- **Xe và hệ thống treo → Cấu hình xe** cho phép thả GLB hoặc chọn glTF kèm BIN và ảnh cùng lúc. Mẫu được đặt trên khung vật lý dài 4 m. Chỉnh góc, độ nâng, trục và bánh để khớp mẫu. Tắt bánh mô phỏng nếu xe có bánh liền thân. Dùng WASD, phím cách để phanh. ZIP gồm HTML chạy ngoại tuyến, mã Three.js + cannon-es và cấu hình phụ thuộc. Mẫu được nhúng vào tệp xuất. Bấm **← Đường đua** để trở lại cảnh ban đầu.

- **Mưa, tuyết và sét** có thể chỉnh mật độ, gió, sương mặt đất và sét. Chọn mưa để bật nước bắn hoặc tuyết để bật lấp lánh. WebGPU tính chuyển động hạt khi khả dụng. Khi không có WebGPU, CPU tính hạt và WebGL 2 dựng hình.

- **Âm thanh không gian** dùng tín hiệu nhiễu thử. Mũi tên chỉ hướng nghe tại tâm cảnh. Xoay camera để đổi hướng hoặc chọn hướng cố định. So sánh phòng gạch, đường hầm, phòng tiêu âm và ngoài trời. Đặt vận tốc về 0 để thử một vị trí nguồn.

- **Ánh sáng gián tiếp · SSGI** có thể bật riêng ánh sáng gián tiếp, khử răng cưa TRAA và nhòe chuyển động. Chỉnh số lượt khử nhiễu, độ sáng và tương phản. Nếu máy chạy chậm, giảm độ phân giải SSGI xuống 75% hoặc 50%.

- **Hồ nước tương tác** cho phép tạo gợn bằng chuột hoặc đặt số giọt mưa mỗi giây. Chọn bán kính và độ mạnh trong **Gợn sóng**. Mục **Vật thể** có hình cầu, khối lập phương, nút xuyến và vịt cao su. Dùng nút ☰ để xem hướng dẫn.

- **Biển và sóng vỡ bờ** có tám góc nhìn và sáu màu nước. Mở **Sóng ven bờ** để chỉnh hình dạng sóng và bụi nước. Vào **Mặt nước** để chỉnh bọt, khúc xạ và vân sáng đáy biển. Bật **Hiện hiệu năng** nếu muốn xem tốc độ dựng hình.

## Phạm vi dữ liệu

Có 1.582 GLB cục bộ trong phần mở rộng đường phố và nội thất. Trong 7.953 mẫu Amazon Berkeley Objects, 18 mẫu nằm trong nhóm cục bộ, 1 mẫu được nhúng trong trình xem và 7.934 mẫu nạp GLB trực tuyến. Các ảnh thu nhỏ có sẵn trên máy và không phải ảnh kết cấu dùng để dựng mô hình. Khi nguồn trực tuyến không phản hồi, hãy dùng Thử lại hoặc liên kết GLB gốc.

[Báo cáo vật liệu Amazon](Kiem-tra-vat-lieu-ABO.csv) ghi nhận 8.006 vật liệu và 24.216 ảnh có tham chiếu trong các GLB gốc. Kiểm tra liên kết ảnh và tọa độ UV không xác nhận độ nét khi dựng từng mẫu.

Đã đối chiếu siêu dữ liệu GLB của 7.953 mẫu Amazon với danh sách tệp nguồn. Có 4 tệp gốc không nhúng ảnh. Trong đó, chân nến B07B8JXP8G dùng vật liệu báo lỗi màu hồng. Forma3D dựng lại kính và đế bê tông dựa trên ảnh tham khảo. Bản sửa giữ 2.820 tam giác và được tải mặc định. Liên kết Amazon ABO vẫn mở tệp nguồn. Đã kiểm tra dữ liệu hình học và ảnh của 17 GLB trên 100 MB. Đã đối chiếu 8 tệp tải qua Chrome với bản gốc trước khi sửa chân nến. Phép kiểm tra này không đánh giá hình ảnh của từng mô hình trực tuyến. Khả năng hiển thị phụ thuộc trình duyệt, GPU và dung lượng bộ nhớ.

## Khi chia sẻ

Tải kèm ghi công hoặc giấy phép của từng nguồn. Giữ các tệp giấy phép của cảnh mô phỏng cạnh bản HTML nếu phân phối lại. Nút tải miễn phí không thay đổi điều kiện sử dụng của tác giả. Bản trực tuyến được triển khai trên Cloudflare Pages.

- **Bầu trời → Tạo hành tinh** dùng mã nguồn MIT từ eashba/planets-generator. Có thể tạo hành tinh ngẫu nhiên, đổi góc nhìn và tải cảnh HTML để chạy ngoại tuyến.

- **Bầu trời → Thiên hà** dùng dgreenheck/webgpu-galaxy (MIT). Mặc định 100.000 hạt, tải HTML để chạy ngoại tuyến trên thiết bị có WebGPU.
