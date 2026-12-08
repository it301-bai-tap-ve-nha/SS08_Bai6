# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Dòng lệnh playlist.add_first(code) ở cuối hàm làm biến playlist.size tăng thêm 1. Trong mã cũ, khi gỡ node ZM003 ở giữa danh sách bằng lệnh prev.next = prev.next.next, hàm quên chưa giảm playlist.size -= 1 để bù lại (hoặc nên dời trực tiếp node cũ lên đầu thay vì gọi add_first tạo thêm node mới).

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Ở lần gọi thứ hai với ZM004 (đang đứng cuối danh sách), sau khi gỡ khỏi vị trí cuối thì con trỏ playlist.tail vẫn đang trỏ tới node ZM004 cũ đã bị tách khỏi danh sách. Cần thêm đoạn kiểm tra ngay sau khi gỡ node: nếu target is playlist.tail (tức node vừa gỡ là node cuối) thì cập nhật playlist.tail = prev để lùi tail về node đứng ngay trước nó là ZM002.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Ở lần gọi thứ ba, bài ZM004 đã nằm ngay đầu danh sách (playlist.head). Vòng lặp while của mã cũ chỉ bắt đầu xét từ prev.next (tức node thứ hai trở đi) nên hoàn toàn bỏ qua node đầu tiên. Do không tìm thấy ZM004 ở phía sau nên không có node nào bị gỡ, sau đó hàm vẫn chạy tiếp xuống lệnh playlist.add_first("ZM004") chèn thêm một node ZM004 nữa vào đầu, làm danh sách bị trùng hai bài ZM004.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Vòng lặp while duyệt lần lượt qua từng node cho tới cuối danh sách (khi prev.next is None) rồi tự kết thúc mà không khớp với ZM999. Vì mã cũ không kiểm tra xem có thực sự tìm thấy bài hay không nên vẫn chạy thẳng xuống dưới gọi playlist.add_first("ZM999") và mặc định trả về True.

## 5. Vì sao ZM005 không xuất hiện?

Do ở lần gọi thứ hai, con trỏ playlist.tail vẫn kẹt ở node ZM004 cũ đã bị ngắt kết nối khỏi chuỗi danh sách chính (chuỗi chính từ head kết thúc ở ZM002 -> None). Khi gọi playlist.add_last("ZM005"), bài ZM005 được nối vào sau node ZM004 cũ đó nên khi duyệt từ head đi xuống thì không bao giờ chạm tới ZM005.

## 6. Vì sao danh sách rỗng báo AttributeError?

Khi gọi play_now trên danh sách rỗng, playlist.head mang giá trị None nên biến prev cũng bằng None. Ngay tại dòng điều kiện while prev.next is not None:, Python cố truy cập thuộc tính next của đối tượng NoneType nên phát sinh lỗi AttributeError.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Kiểm tra playlist.head is None, không thay đổi danh sách | False |
| Bài đã ở đầu | Kiểm tra playlist.head.value == code, giữ nguyên danh sách | True |
| Bài ở giữa | Gỡ node khỏi vị trí hiện tại (prev.next = target.next) và nối lên đầu làm head mới | True |
| Bài ở cuối | Gỡ node cuối, lùi playlist.tail = prev rồi đưa node đó lên làm head mới | True |
| Không có bài | Duyệt hết danh sách không gặp mã cần tìm, giữ nguyên danh sách | False |

## 8. Big-O thời gian của play_now và lý do

Độ phức tạp thời gian của hàm play_now là O(n), với n là số bài hát hiện có trong danh sách. Phần quyết định chi phí này là vòng lặp while phải duyệt tuần tự từ đầu danh sách để tìm bài hát có mã khớp yêu cầu (trường hợp xấu nhất bài nằm ở cuối danh sách hoặc không tồn tại sẽ phải duyệt qua toàn bộ n node); còn thao tác ngắt liên kết và nối node lên đầu danh sách chỉ tốn thời gian O(1).