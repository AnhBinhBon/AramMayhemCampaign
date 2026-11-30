# DANH MỤC 17 HÌNH ẢNH VÀ SƠ ĐỒ MINH HỌA TRONG BÁO CÁO ĐỒ ÁN MÔN HỌC

Tài liệu này liệt kê đầy đủ danh sách 17 tệp hình ảnh (`>= 5 hình` theo quy chuẩn hệ thống kiểm tra) nằm trong thư mục `img/` cùng cấp với tệp báo cáo `BAO_CAO_DO_AN_ARAM_MAYHEM_CAMPAIGN.md`, bao gồm 4 sơ đồ kiến trúc/thuật toán và 13 ảnh chụp màn hình thực tế độ phân giải `1280x720` được ghi nhận trực tiếp từ trò chơi đang vận hành trên Godot Engine 4.7.2.

---

## Phần A: 4 Sơ đồ kiến trúc và giải thuật (Chương 2)

1. `so_do_1_kien_truc_phan_tang.png` — Sơ đồ kiến trúc tổng thể phân tầng bốn lớp và kênh sự kiện trung tâm (Hình 2.1).
2. `so_do_2_luong_du_lieu_va_chi_so.png` — Mô hình luồng dữ liệu hướng tài nguyên `Resource` và cơ chế khóa nguồn biến đổi chỉ số động trong `PlayerStats` (Hình 2.2).
3. `so_do_3_vong_lap_chien_dich.png` — Lưu đồ luồng trạng thái chiến dịch bảy đợt đấu kết hợp bốc lõi nâng cấp và cửa hàng sáu ô (Hình 2.3).
4. `so_do_4_fsm_trum_cuoi.png` — Mô hình máy trạng thái hữu hạn (FSM) điều phối bảy trạng thái và Pha 2 Cuồng Nộ của Trùm Cuối Sứ Giả Khe Nứt (Hình 2.4).

---

## Phần B: 13 Ảnh chụp màn hình thực tế từ trò chơi (Chương 3)

1. `hinh_1_menu_chinh.png`
   - Bối cảnh chụp: Màn hình Menu Chính ngay khi khởi chạy trò chơi (`MainMenu.tscn`).
   - Nội dung hiển thị trên màn hình: Tiêu đề ARAM MAYHEM CAMPAIGN, dòng kỷ lục điểm cao nhất, hướng dẫn phím điều khiển Q - E - SPACE và các nút Bắt đầu chiến dịch, Hướng dẫn, Thoát trò chơi.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.1 (Hình 3.1).

2. `hinh_2_chon_nhan_vat.png`
   - Bối cảnh chụp: Màn hình Chọn Chiến Binh Xuất Kích (`CharacterSelect.tscn`).
   - Nội dung hiển thị trên màn hình: Đầy đủ 4 thẻ tướng (Vayne - Xạ Thủ, Xin Zhao - Đấu Sĩ, Garen - Đỡ Đòn, Lux - Pháp Sư) với hình đại diện tách nền, thông số vũ khí rời, mô tả bộ 3 kỹ năng Q - E - SPACE và ô Hộp kiểm (CheckBox) đang tích chọn.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.1 (Hình 3.2).

3. `hinh_3_phuc_loi_dau_tran.png`
   - Bối cảnh chụp: Giao diện Lật Thẻ Phúc Lợi Ngẫu Nhiên đầu ván đấu (`BonusRevealUI.tscn`).
   - Nội dung hiển thị trên màn hình: Thẻ Phúc lợi đã mở hiển thị biểu tượng, tên phúc lợi, mô tả hiệu ứng cộng thêm đầu trận và nút xác nhận tiến vào Đợt 1.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.1 (Hình 3.3).

4. `hinh_4_ban_do_va_hud_lol.png`
   - Bối cảnh chụp: Toàn cảnh Đấu trường đầu Đợt 1 (`Game.tscn`).
   - Nội dung hiển thị trên màn hình: Mặt sàn Cầu Đấu Trường song sinh thái (nửa trái Tím Linh Hoa, nửa phải Lục Bảo, Quảng trường cổ ngữ ở tâm, thác nước vực thẳm) và Thanh HUD Đáy chuẩn Liên Minh Huyền Thoại (bảng 8 chỉ số, khung Avatar, 4 ô P - Q - E - SPACE, thanh Máu/Hồi chiêu và lưới 6 ô đồ).
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.2 (Hình 3.4).

5. `hinh_5_vayne_xa_thu_chien_dau.png`
   - Bối cảnh chụp: Màn chơi chiến đấu khi điều khiển Vayne - Xạ Thủ (AD).
   - Nội dung hiển thị trên màn hình: Nhân vật Vayne cầm đối tượng Nỏ Bạc Bóng Đêm bắn tầm xa vào đàn lính đỏ và kích hoạt vệt sáng kỹ năng Nhào Lộn Q hoặc Kết Án E đẩy lùi làm choáng quái.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.2 (Hình 3.5).

6. `hinh_6_xinzhao_dau_si_chien_dau.png`
   - Bối cảnh chụp: Màn chơi chiến đấu khi điều khiển Xin Zhao - Đấu Sĩ.
   - Nội dung hiển thị trên màn hình: Nhân vật Xin Zhao cầm Trường Thương Tể Tướng lao vào giữa bầy lính với hiệu ứng vòng quét Bán Nguyệt Thương hoặc mũi đâm Liên Hoàn Tam Kích.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.2 (Hình 3.6).

7. `hinh_7_garen_va_lux_ky_nang.png`
   - Bối cảnh chụp: Màn chơi chiến đấu thể hiện kỹ năng diện rộng của Garen hoặc Lux.
   - Nội dung hiển thị trên màn hình: Vòng xoay đại kiếm vàng rực của chiêu Phán Quyết / Đại Kiếm Ánh Sáng Công Lý Demacia hoặc tia đại pháo laser dài xuyên màn hình Cầu Vồng Tối Thượng của Lux.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.2 (Hình 3.7).

8. `hinh_8_chon_loi_bac_vang.png`
   - Bối cảnh chụp: Màn hình Chọn Lõi Nâng Cấp sau Đợt 1 hoặc Đợt 3 (`AugmentUI.tscn`).
   - Nội dung hiển thị trên màn hình: 3 cột thẻ Lõi nâng cấp viền Bạc hoặc Vàng kèm huy hiệu biểu tượng tròn, nhãn phân loại (Tags) và các nút đổi lại riêng lẻ dưới chân từng thẻ.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.3 (Hình 3.8).

9. `hinh_9_chon_loi_kim_cuong.png`
   - Bối cảnh chụp: Màn hình Chọn Lõi Nâng Cấp Bậc Kim Cương sau Đợt 5 (`AugmentUI.tscn`).
   - Nội dung hiển thị trên màn hình: 3 cột thẻ Lõi Bậc Kim Cương (Prismatic) khung viền ánh tím hồng như Cú Đấm Thần Bí, Găng Bảo Thạch hoặc Vũ Khí Siêu Nhiên.
   - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.3 (Hình 3.9).

10. `hinh_10_cua_hang_trang_bi_6_o.png`
    - Bối cảnh chụp: Màn hình Cửa Hàng Trang Bị Giữa Đợt (`ShopUI.tscn`).
    - Nội dung hiển thị trên màn hình: 4 ô trang bị ngẫu nhiên đang bày bán, chi phí nút Làm mới (Reroll), khay Túi đồ 6 ô đã mua một số trang bị và bảng tóm tắt chỉ số cập nhật trực tiếp.
    - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.3 (Hình 3.10).

11. `hinh_11_dot_chuan_bi_wave6.png`
    - Bối cảnh chụp: Giao tranh tại Đợt 6 Chuẩn Bị trước thềm đấu Trùm.
    - Nội dung hiển thị trên màn hình: Dòng tiêu đề ĐỢT 6: CHUẨN BỊ (VÀNG x2), mật độ đông đảo cả 4 chủng loại lính (Đánh gần, Siêu cấp, Pháp sư, Xe pháo) và nhiều đồng vàng rơi trên mặt cầu.
    - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.4 (Hình 3.11).

12. `hinh_12_dai_chien_trum_su_gia.png`
    - Bối cảnh chụp: Trận đấu Trùm Cuối tại Đợt 7 (`FinalBoss.tscn`).
    - Nội dung hiển thị trên màn hình: Trùm Sứ Giả Khe Nứt khổng lồ ở tâm đấu trường, thanh máu BossHPBar hiển thị mốc 100.000 máu trên đỉnh màn hình, vệt ngắm đỏ cảnh báo lao húc hoặc vòng đạn năng lượng tỏa tròn 360 độ.
    - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.4 (Hình 3.12).

13. `hinh_13_tong_ket_chien_dich.png`
    - Bối cảnh chụp: Màn hình Tổng Kết Chiến Thắng Chiến Dịch (`ResultUI.tscn`).
    - Nội dung hiển thị trên màn hình: Thông báo Chiến thắng Chiến dịch, Tổng điểm đạt được, Kỷ lục điểm cao nhất, danh sách các Lõi nâng cấp và trọn bộ 6 trang bị đã sử dụng.
    - Vị trí trong báo cáo: Chương 3, Tiểu mục 3.2.4 (Hình 3.13).
