# Bonus — “Đêm giả” có thay được đêm thật không?

## Thiết lập

C được huấn luyện từ D19-v1 cộng 27 ảnh ban ngày được làm tối bằng phép tăng cường của lab, với nhãn kế thừa từ ảnh cha. A là D19-v1; B là D19-v2 đã bổ sung ảnh pool được gán nhãn. Cả ba mô hình được đánh giá trên cùng tập test niêm phong.

## Kết quả trên lát tối

| Mô hình | mAP50 toàn test | mAP50 tối | Recall tối | Recall người tối |
|---|---:|---:|---:|---:|
| A · D19-v1 | 0.299 | 0.298 | 0.330 | 0.300 |
| B · D19-v2 | 0.299 | 0.311 | 0.348 | 0.299 |
| C · v1 + đêm giả | 0.295 | 0.301 | 0.345 | 0.309 |

So với A, C tăng recall người tối 0.009 và mAP50 tối 0.003, nhưng mAP50 toàn test giảm 0.004. So với B, C tăng recall người tối 0.010, nhưng mAP50 tối giảm 0.010 và recall tối giảm 0.003. Mức tăng recall người của C chưa đạt ngưỡng cải thiện 0.020 mà giao thức A/B đã khóa.

## Diễn giải

Ảnh đêm giả có ích như dữ liệu bổ sung: trong lần đo này, C có recall người tối cao hơn A và B. Tuy nhiên, C không thay thế được dữ liệu đêm thật; phép biến đổi không tái tạo đầy đủ đèn đường/đèn xe sáng cục bộ, phản xạ, vùng tối không đều, nhòe chuyển động và đặc điểm cảm biến của các phiên đêm thật. Test chỉ có 42 khung tối thuộc 10 phiên có người, và lần chạy này không tính khoảng tin cậy bootstrap riêng cho C, nên cần thêm các phiên đêm độc lập để xác nhận kết quả.
