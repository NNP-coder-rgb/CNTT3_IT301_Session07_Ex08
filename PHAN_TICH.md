# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Sau play_first(), current trỏ tới bài đầu danh sách là ZM001.
Sau next_song(), current dời theo next sang ZM002.
Lệnh prev_song() trong mã hiện tại lại viết self.current = self.current.next, tức là dời current theo liên kết next (đi tiến thay vì đi lùi), nên current nhảy sang ZM003 thay vì quay về ZM001.

## 2. Dòng lệnh cần sửa trong prev_song

Trong prev_song(), sửa dòng:
self.current = self.current.next --> self.current = self.current.prev

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Do lỗi ở câu 1, trước lần bấm prev_song() thứ hai thì current đang ở ZM003 (bài cuối, có current.next là None).
Sau lệnh gán self.current = self.current.next, giá trị của current trở thành None.
Đến dòng return "Đang phát: " + self.current.value, chương trình cố truy cập thuộc tính .value trên None (kiểu NoneType). Vì None không có thuộc tính value nên Python báo lỗi: AttributeError: 'NoneType' object has no attribute 'value'.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Khi current bị gán thành None, trình phát mất hoàn toàn dấu vết bài đang phát — không còn tham chiếu tới node cũ để giữ nguyên hay quay lại.
Vì vậy, phải kiểm tra biên (self.current.next is None hoặc self.current.prev is None) trước khi gán self.current. Nếu đang ở biên thì giữ nguyên self.current và trả về thông báo ngay; nếu kiểm tra sau khi dời thì con trỏ đã bị ghi đè thành None.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Đang ở bài cuối: self.current.next is None
Đang ở bài đầu: self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Với trình phát mới mở (new_player = Player()), self.current là None (chưa phát bài nào).
Trong mã hiện tại, khi gọi next_song(), chương trình báo lỗi AttributeError: 'NoneType' object has no attribute 'next' ngay ở dòng: self.current = self.current.next (vì truy cập .next trên None).

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách trống, self.head là None. Mã hiện tại gán self.current = self.head (None), rồi chạy self.current.value nên gây lỗi AttributeError: 'NoneType' object has no attribute 'value'.
Cách sửa: Kiểm tra if self.head is None: trước; nếu đúng thì trả về "Danh sách phát đang trống." (giữ self.current là None), ngược lại mới gán self.current = self.head và trả về "Đang phát: " + self.current.value.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Với danh sách liên kết đôi: mỗi lần bấm "Bài trước" hoặc "Bài tiếp theo" chỉ tốn 1 bước (độ phức tạp O(1)), bất kể danh sách có 3 bài hay 3.000 bài, vì node hiện tại trỏ trực tiếp tới cả prev và next.
Nếu dùng danh sách liên kết đơn (chỉ có next, không có prev): nút "Bài trước" không thể lùi trực tiếp mà phải duyệt từ head theo next cho tới node có node.next == current. Trong trường hợp xấu nhất (đang ở bài cuối), thao tác này tốn n - 1 bước (độ phức tạp O(n); với 3.000 bài là tới 2.999 bước).

## Bảng trạng thái (nên điền)

| Thao tác            | current trước | current sau | Thông báo trả về                      |
| ------------------- | ------------- | ----------- | ------------------------------------- |
| play_first()        | None          | ZM001       | Đang phát: ZM001                      |
| next_song()         | ZM001         | ZM002       | Đang phát: ZM002                      |
| prev_song()         | ZM002         | ZM001       | Đang phát: ZM001                      |
| prev_song()         | ZM001         | ZM001       | Đã ở bài đầu, không thể lùi.          |
| next_song() ở ZM003 | ZM003         | ZM003       | Đã ở bài cuối, không thể chuyển tiếp. |
