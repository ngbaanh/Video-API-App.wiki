# Giới thiệu chung
Wistia là một trang web hỗ trợ upload và xử lí video, sau đó mang video đó đi nhúng vào các trang phim, chia sẻ blog hoặc mạng xã hội (và thường dành cho Dev, tài liệu hướng dẫn đầy đủ dễ hiểu). Tuy nhiên nó có một số API có thể áp dụng vào dự án hiện tại:
- Upoad Video từ 1 URL cho trước, hoặc upload từ file.
- Trích ảnh từ video tại 1 thời điểm nào đó.

Ứng dụng vào dự án: 
- Từ Video API của Microsoft lấy được khung thời gian 1 khuôn mặt xuất hiện.
- Upload video kết quả từ Microsoft (chỉ lưu trữ 24h) sang Wistia bằng API upload.
- Trích asset informations từ video mới uplaod thông qua hashed_id trong json trả về, lấy ra asset URL.
- Từ asset URL sử dụng get request với param **video_still_time** để trích ảnh tại giây thứ nào đó của Video.
- Từ ảnh trả về sử dụng FaceAPI của Microsoft để so sánh với CSDL đã có.

# Các bước
## Lấy API Access Token 
- Đến [https://wistia.com](https://wistia.com) để tạo tài khoản wistia và đăng nhập 
- Sau khi kích hoạt email, chọn Menu **Account** -> **Settings** -> **API Access** (bên phải)
- Mặc định 1 token đã được tạo, đổi tên thành **api_password**
- Mọi thao tác trên API sẽ dùng token này để xác thực, Wistia chỉ chấp nhận giao thức HTTPS với token còn hiệu lực và chưa hết số lần giới hạn request.

## Tạo project
_Project là nơi lưu giữ các file video mình sẽ upload_
- Tại trang chủ, chọn **Projects** -> **New Project**
- Sau đó sẽ được chuyển hướng đến 1 trang mới, nhìn lên URL thì cái chuỗi sau cùng chính là **project_id** (sẽ dùng trong Upload API)

## Upload API
_Để xử lí được Video với wistia thì phải upload video lên 1 project nào đó_
- Tham khảo: [https://wistia.com/doc/upload-api](https://wistia.com/doc/upload-api)
- Phương thức chấp nhận: `POST https://upload.wistia.com`
- Các tham số:

1. `api_password`: cái access token đã tạo ở bước 1, dùng để xác thực, sai thì không thể làm gì tiếp theo đc.
1. `project_id`: ID của project nơi video của mình sẽ được upload vào, đã có ở bước trên.
1. `url`: địa chỉ file video (đuôi MP4) sẽ upload vào wistia.
1. `name`: tên file mới khi upload lên, nếu không có tham số này thì tên file cũ sẽ được đặt tên, khuyến cáo randomize 1 filename mới cho nó đề phòng trùng tên khi upload.

- Response JSON: 1 đống nhưng chỉ cần quan tâm đến `hashed_id` là đủ
- Ví dụ khi upload video thành công: https://ngbaanh-qb.wistia.com/medias/wqg2jypmkk (`hashed_id = wqg2jypmkk`)

## Lấy thumbnail
- Từ hashed_id ở trên (ví dụ: `abc123`), lấy asset info lại địa chỉ: `https://api.wistia.com/v1/medias/abc123.json?api_password=access_token_ở_đây` theo phương thức GET.
- JSON trả về 1 đống, không cần quan tâm thứ khác, tìm đến `assets[0].url` (sẽ có nhiều format khác nhau nhưng cái đầu tiên là video gốc), url có dạng `http://embed.wistia.com/deliveries/abc_def_xyz.bin`
- Từ `url` ở trên, bỏ đuôi `bin`, đổi thành đuôi `jpg`, thêm param `video_still_time` vị trí hình của giây thứ nào đó thành `http://embed.wistia.com/deliveries/abc_def_xyz.jpg?video_still_time=5`
- Địa chỉ trên sẽ trả về hình ở giây thứ 5 trong video. Ví dụ hình cho video ở trên: http://embed.wistia.com/deliveries/363d2d7457a6df00339ba92f51537a26581674c8.jpg?video_still_time=5
- Lấy URL này nhét vào FaceAPI của Microsoft để tiến hành nhận dạng khuôn mặt.

## Xong.
_Nguyễn Bá Anh; baanh.nguyen@outlook.com_