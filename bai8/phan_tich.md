1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Sau khi gọi play_first(), current trỏ đến node đầu tiên ZM001.

Sau khi gọi next_song(), current trỏ đến node ZM002.

Tuy nhiên, trong mã nguồn cũ, phương thức prev_song() lại sử dụng:

    self.current = self.current.next

Lệnh này khiến current di chuyển theo liên kết next, tức là đi tới bài tiếp theo thay vì bài trước.

Vì vậy, khi đang ở ZM002 và bấm "Bài trước", chương trình lại chuyển đến ZM003.

2. Dòng lệnh cần sửa trong prev_song

Dòng lệnh cũ:

    self.current = self.current.next

Cần sửa thành:

    self.current = self.current.prev

Vì danh sách liên kết đôi có hai liên kết:
- next: trỏ đến node tiếp theo.
- prev: trỏ đến node đứng trước.

Do đó, muốn lùi về bài trước phải sử dụng prev.

3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Sau lần bấm "Bài trước" thứ nhất theo mã nguồn cũ, current đang trỏ đến ZM003.

Khi bấm "Bài trước" lần thứ hai, chương trình thực hiện:

    self.current = self.current.next

Vì ZM003 là bài cuối cùng nên current.next có giá trị None.

Sau phép gán, current trở thành None.

Tiếp theo, chương trình thực hiện:

    return "Đang phát: " + self.current.value

Lúc này current là None nên không thể truy cập thuộc tính value.

Python phát sinh lỗi:

    AttributeError: 'NoneType' object has no attribute 'value'

4. Vì sao phải kiểm tra biên trước khi dời current?

Phải kiểm tra biên trước khi thay đổi current để tránh làm mất vị trí bài hát đang phát.

Nếu đang ở bài cuối mà vẫn di chuyển theo next, current sẽ trở thành None.

Nếu đang ở bài đầu mà vẫn di chuyển theo prev, current cũng sẽ trở thành None.

Khi current trở thành None, chương trình mất dấu bài hát đang phát và có thể phát sinh lỗi khi truy cập thuộc tính value.

Vì vậy, cần kiểm tra điều kiện biên trước khi di chuyển.

Nếu không thể di chuyển, current phải giữ nguyên và trả về thông báo tương ứng.

5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Điều kiện nhận biết đang ở bài cuối:

    self.current.next is None

Điều kiện nhận biết đang ở bài đầu:

    self.current.prev is None

Hai điều kiện này chỉ cần sử dụng current, không cần kiểm tra head hoặc tail.

Lưu ý: Phải kiểm tra current is None trước khi truy cập current.next hoặc current.prev.

6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Khi tạo một Player mới:

    new_player = Player()

Trong hàm __init__, current được khởi tạo bằng None.

Do đó, current là None vì chưa có bài hát nào được phát.

Trong mã nguồn cũ, next_song() thực hiện:

    self.current = self.current.next

Vì self.current đang là None nên không thể truy cập thuộc tính next.

Python phát sinh lỗi:

    AttributeError: 'NoneType' object has no attribute 'next'

Lỗi xảy ra tại dòng:

    self.current = self.current.next

Cần kiểm tra current is None trước khi thực hiện thao tác chuyển bài.

Thông báo đúng là:

    Chưa phát bài nào.
7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Trong mã nguồn cũ, play_first() thực hiện:

    self.current = self.head
    return "Đang phát: " + self.current.value

Nếu danh sách trống thì head là None.

Khi đó current cũng trở thành None. Việc truy cập current.value gây ra lỗi AttributeError.

Cần kiểm tra danh sách trống trước khi phát:

    if self.head is None:
        self.current = None
        return "Danh sách phát đang trống."

Nếu danh sách có bài thì gán current = self.head và trả về thông báo đang phát bài đầu tiên.

8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Với danh sách liên kết đôi, mỗi node có hai con trỏ prev và next.

Các thao tác next_song() và prev_song() chỉ cần:
- Kiểm tra current.
- Kiểm tra liên kết tương ứng.
- Cập nhật current.

Mỗi thao tác có độ phức tạp thời gian O(1), tức là thời gian thực hiện không phụ thuộc vào số lượng bài hát.

Dù danh sách có 3 bài hay 3.000 bài, mỗi lần chuyển bài vẫn chỉ cần số bước cố định.

Nếu sử dụng danh sách liên kết đơn, mỗi node chỉ có con trỏ next và không có prev.

Muốn tìm bài trước, chương trình phải duyệt từ head đến node đứng ngay trước current.

Vì vậy:
- Trường hợp tốt nhất: O(1) nếu current đang ở node đầu.
- Trường hợp xấu nhất: O(n) nếu current ở cuối danh sách.
- Trung bình: O(n).

Do đó, danh sách liên kết đôi phù hợp hơn với trình phát nhạc cần hỗ trợ chuyển bài theo cả hai chiều.


BẢNG TRẠNG THÁI

| Thao tác    | current trước | current sau | Thông báo trả về |
| play_first()| None          | ZM001       | Đang phát: ZM001 |
| next_song() | ZM001         | ZM002       | Đang phát: ZM002 |
| prev_song() | ZM002         | ZM001       | Đang phát: ZM001 |
| prev_song() | ZM001         | ZM001       | Đã ở bài đầu, không thể lùi. |
| next_song() | ZM001         | ZM002       | Đang phát: ZM002 |
| next_song() | ZM002         | ZM003       | Đang phát: ZM003 |
| next_song() | ZM003         | ZM003       | Đã ở bài cuối, không thể chuyển tiếp. |
| next_song() | ZM003         | ZM003       | Đã ở bài cuối, không thể chuyển tiếp. |
