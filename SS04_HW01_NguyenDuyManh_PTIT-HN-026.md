Đáp án được chọn: B
Vì sao B là phương án tối ưu nhất?

Phương án B đáp ứng đầy đủ 5 thành phần của một prompt tốt:

Thành phần		Thể hiện trong phương án B
Vai trò (Role)		"Đóng vai trò là một Java Senior Developer"
Mục tiêu (Objective)	Refactor nested if-else thành Guard Clauses
Ngữ cảnh (Context)	Làm việc với class DiscountService có logic rẽ nhánh phức tạp
Ràng buộc (Constraints)	Giữ nguyên nghiệp vụ, không đổi input/output, dùng Java 11
Định dạng (Format)	Trả về mã Java hoàn chỉnh kèm giải thích

=> Nhờ đó AI hiểu rõ phải làm gì, làm như thế nào và không được thay đổi logic nghiệp vụ.

Loại phương án A

Prompt: "Tái cấu trúc code Java trên để nó đẹp hơn."

Nhược điểm:

Quá mơ hồ, "đẹp hơn" không phải yêu cầu kỹ thuật cụ thể.
Không yêu cầu dùng Guard Clauses.
Không có ràng buộc giữ nguyên nghiệp vụ.
Không quy định định dạng đầu ra.

=> AI có thể chỉ format lại code hoặc đổi tên biến mà không giải quyết vấn đề.

Loại phương án C

Prompt: "Bỏ bớt if-else lồng nhau và sử dụng Stream API..."

Nhược điểm:

Stream API không phù hợp để xử lý logic rẽ nhánh nghiệp vụ.
Tập trung vào "viết ngắn gọn" thay vì "dễ đọc, dễ bảo trì".
Không yêu cầu giữ nguyên nghiệp vụ.
Không bắt buộc sử dụng Guard Clauses.

=> Có nguy cơ tạo code khó đọc hoặc làm thay đổi logic tính chiết khấu.