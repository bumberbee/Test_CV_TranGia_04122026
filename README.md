# Bài 2 — Workflow báo cáo

Trang demo tiếng Việt để so sánh **luồng mẫu gửi ngay** và **luồng đã sửa có bước duyệt**. Hai luồng dùng chung dữ liệu đầu vào, nhưng có báo cáo, trạng thái và nhật ký gửi độc lập.

## 1. Mở trang demo

- Nhấp đúp [index.html](index.html) để mở bằng trình duyệt có bật JavaScript.
- Trên máy đang làm bài, có thể nhập `file:///D:/Test_CV/index.html` vào thanh địa chỉ.
- Không cần cài thư viện, chạy backend hoặc cấu hình API key. HTML, CSS và JavaScript nằm trong một file.
- Desktop hiển thị hai luồng song song; điện thoại hiển thị lần lượt theo chiều dọc.

Nếu triển khai GitHub Pages từ nhánh `main`, thư mục `/ (root)`, địa chỉ dự kiến là:

<https://bumberbee.github.io/Test_CV_TranGia_04122026/>

Địa chỉ trên chỉ hoạt động sau khi GitHub Pages được cấu hình và triển khai thành công.

## 2. Dữ liệu và kết quả tổng hợp

| Nhân viên | Khách mới | Báo giá | Đơn chốt |
| --- | ---: | ---: | ---: |
| Sale A | 5 | 2 | 1 |
| Sale B | 3 | 1 | 0 |
| Sale C | 2 | null — thiếu số liệu | 1 |
| **Tổng đã ghi nhận** | **10** | **3** | **2** |

- Sale C phải có cảnh báo **thiếu số báo giá**. Tổng 3 báo giá chỉ gồm số liệu đã ghi nhận, chưa phải tổng đầy đủ của cả ba sale.
- **0 đơn chốt của Sale B là số liệu hợp lệ**, không được xem là thiếu dữ liệu.
- Chỉnh nội dung bản nháp chỉ thay đổi văn bản báo cáo; không thay đổi dữ liệu đầu vào hoặc các ô tổng hợp dùng chung.

## 3. Thử luồng mẫu

Sơ đồ: **Đọc dữ liệu → Tổng hợp báo cáo → Gửi thông báo → Cập nhật trạng thái đã gửi**.

1. Bấm **Đặt lại demo từ đầu** nếu muốn bắt đầu với trạng thái trống.
2. Trong khung **Luồng mẫu**, bấm **Chạy luồng mẫu**.
3. Kiểm tra ID báo cáo, ví dụ `GOC-001`, trạng thái **Đã gửi** và **1 lượt gửi của báo cáo này**.
4. Đọc nội dung báo cáo và **Nhật ký gửi mô phỏng**: có tổng 10 khách mới, 2 đơn chốt, 3 báo giá đã ghi nhận và cảnh báo Sale C thiếu số báo giá. Nội dung thông báo phải khớp báo cáo.
5. Bấm **Chạy luồng mẫu** lần nữa: xuất hiện báo cáo mới, ví dụ `GOC-002`, cũng có đúng 1 lượt gửi. Tổng toàn luồng lúc này là 2 báo cáo và 2 lượt gửi.
6. Dùng ô chọn **Báo cáo** để xem lại từng ID; trạng thái, nội dung và nhật ký hiển thị thuộc đúng báo cáo đang chọn.

Luồng này không có bước duyệt. Mỗi lần chạy tạo báo cáo mới rồi gửi ngay; đây là hành vi bình thường của luồng gốc.

## 4. Thử luồng mẫu đã sửa

### 4.1. Tạo, sửa, lưu và duyệt

1. Trong khung **Luồng mẫu đã sửa**, bấm **Tạo bản nháp**.
2. Kiểm tra ID riêng, ví dụ `DUYET-001`, trạng thái **Chờ duyệt**, **0 lượt gửi** và nhật ký chưa có thông báo.
3. Kiểm tra cảnh báo thiếu số báo giá của Sale C.
4. Thêm dòng sau vào cuối **Nội dung bản nháp**:

   ```text
   Sale C bổ sung số báo giá trước 17h
   ```

5. Bấm **Lưu chỉnh sửa**. Nhãn cạnh nội dung chuyển thành **Đã lưu bản nháp**.
6. Bấm **Duyệt và gửi**.
7. Kiểm tra trạng thái **Đã gửi**, đúng **1 lượt gửi** và toàn bộ nội dung trong nhật ký khớp bản nháp đã lưu, bao gồm câu vừa thêm.
8. Nội dung được khóa chỉnh sửa sau khi gửi. Nhật ký lưu bản sao văn bản tại thời điểm gửi.

Có thể lưu nhiều lần trước khi duyệt; lần duyệt sử dụng nội dung đã lưu mới nhất.

### 4.2. Kiểm tra chỉnh sửa chưa lưu

1. Tạo một bản nháp mới.
2. Thay đổi nội dung nhưng chưa bấm **Lưu chỉnh sửa**.
3. Bấm **Duyệt và gửi**.
4. Kết quả mong đợi: hiện nhắc **Có chỉnh sửa chưa lưu**, báo cáo vẫn **Chờ duyệt**, **0 lượt gửi** và nhật ký chưa có thông báo.
5. Bấm **Lưu chỉnh sửa**, sau đó **Duyệt và gửi** để hoàn thành.

Nội dung trống hoặc chỉ có khoảng trắng không được lưu.

### 4.3. Kiểm tra từ chối

1. Bấm **Tạo bản nháp** để tạo báo cáo khác.
2. Bấm **Từ chối**.
3. Kết quả mong đợi: trạng thái **Đã từ chối**, **0 lượt gửi**, nhật ký trống và nút duyệt bị vô hiệu hóa.
4. Báo cáo đã từ chối không thể được duyệt bằng hàm nghiệp vụ. Muốn thử quy trình mới, hãy tạo bản nháp mới.

### 4.4. Kiểm tra gửi lặp và lịch sử

- Mỗi báo cáo chỉ được gửi một lần. Hàm `approveAndSend` kiểm tra theo `reportId`; gọi lại với cùng ID đã gửi sẽ giữ nguyên toàn bộ nhật ký.
- Việc vô hiệu hóa nút duyệt chỉ là phản hồi giao diện. **TC03** bên dưới gọi trực tiếp hàm nghiệp vụ hai lần để kiểm chứng cơ chế này.
- Dùng ô chọn **Báo cáo** để xem lại ID đã gửi, đã từ chối hoặc đang chờ duyệt. Số lượt gửi và nhật ký thuộc riêng ID đang chọn.
- Chỉnh sửa chưa lưu được giữ khi chuyển qua báo cáo khác trong cùng phiên trang.

## 5. Chạy testcase tự động

1. Cuộn đến mục **Kiểm thử**.
2. Bấm **Chạy tất cả testcase**.
3. Kiểm tra tổng kết **4/4 PASS** và kết quả từng ca.
4. Mỗi ca hiển thị tên, bước thực hiện, kết quả mong đợi, kết quả thực tế và từng điều kiện kiểm tra. Nếu có **FAIL**, phần **Điều kiện sai** chỉ rõ kiểm tra không đạt.
5. Có thể bấm chạy lại nhiều lần. Mỗi ca tạo dữ liệu và trạng thái riêng, dùng cùng hàm nghiệp vụ với giao diện và không thay đổi phần demo thao tác tay.

| Ca | Nội dung kiểm tra | Kết quả cần đạt |
| --- | --- | --- |
| TC00 — Luồng mẫu | Chạy từ dữ liệu đầu vào, kiểm tra tổng, cảnh báo và gửi thông báo. | 10 khách mới, 2 đơn chốt, 3 báo giá; cảnh báo Sale C; Sale B có 0 đơn chốt hợp lệ; **Đã gửi**, đúng **1 lượt gửi**. |
| TC01 — Sửa rồi duyệt | Tạo nháp, kiểm tra chưa gửi, thêm câu bổ sung rồi lưu và duyệt. | Trước duyệt **0 lượt gửi**; sau duyệt **Đã gửi**, đúng **1 lượt gửi**; toàn bộ nội dung gửi khớp bản nháp đã sửa. |
| TC02 — Từ chối | Tạo nháp, từ chối, sau đó thử gọi hàm duyệt. | **Đã từ chối**, **0 lượt gửi**; lần thử duyệt bị chặn, trạng thái và nhật ký giữ nguyên. |
| TC03 — Duyệt lặp | Gọi trực tiếp `approveAndSend` hai lần với cùng `reportId`. | Lần đầu **1 lượt gửi**, lần hai vẫn **1 lượt gửi**; toàn bộ nhật ký giữ nguyên. |

Nếu muốn tự gọi hàm duyệt lặp, mở DevTools → Console và chạy đoạn sau. Đoạn này tạo kho thử riêng, không thay đổi demo thao tác tay:

```javascript
{
  const api = window.WorkflowDemo;
  const store = api.createStore('THU-LAP');
  const report = api.createDraft(store);
  api.approveAndSend(store, report.id);
  const afterFirst = api.logsForReport(store, report.id).length;
  const snapshot = JSON.stringify(store.sendLog);
  api.approveAndSend(store, report.id);
  console.table({
    sauLanDau: afterFirst, // 1
    sauLanHai: api.logsForReport(store, report.id).length, // 1
    nhatKyGiuNguyen: JSON.stringify(store.sendLog) === snapshot // true
  });
}
```

## 6. Chạy lại từ đầu và phạm vi mô phỏng

- Bấm **Đặt lại demo từ đầu** để xóa báo cáo, nhật ký, chỉnh sửa chưa lưu và kết quả testcase của phiên hiện tại.
- Tải lại trang cũng đưa toàn bộ demo về trạng thái ban đầu. Dữ liệu chỉ nằm trong bộ nhớ, không lưu lâu dài.
- Tất cả thông báo đều là mô phỏng trên trang; không gửi email, tin nhắn hoặc gọi dịch vụ bên ngoài.
- Demo không sử dụng thư viện, backend, n8n hoặc API key. Cơ chế chống gửi lặp được minh họa bằng xử lý đồng bộ trong bộ nhớ trang.

## 7. Xác minh

Phiên bản demo đã được kiểm tra bằng Node.js và Chrome: **TC00–TC03 đều PASS**. Đã kiểm tra thao tác hai luồng, nhắc lưu trước duyệt, lịch sử từng báo cáo, chạy testcase nhiều lần và nút đặt lại.

Đã kiểm tra bố cục desktop, mô phỏng màn hình rộng 320px và 390px, cùng việc phục vụ trang dưới đường dẫn con `/repository-demo/`. Chưa xác minh trên điện thoại thật hoặc bản triển khai GitHub Pages thực tế.
