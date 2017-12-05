## Return json data

{"err":0,"msg":"SUCCESS",data:null}
err : ErrorCode
0 : SUCCESS
1 : Internal error
2 : Not found
3 : Permission
4 : Invalid input
msg : Chi tiết lỗi
data : Data trả về

* Signkey *

sign = id mongo
ref : Tên người nắm bản quyền
sign :ID mongodb của người nắm bản quyền
VD :
=> https://api-studio.lizks.com/api/v1/copyright/songs?
ref=SKY&sign=5a0e93852cbee50e4a2512b1&time=20171205&created=true



API

1. /api/v1/copyright/*
1.1 `/api/v1/copyright/
Mô tả : lấy toàn bộ thông tin danh sách bài hát đối chiếu
- Params :
* ref : tên của người giữ bản quyền *

* sign : mongoID của người giữ bản quyền *
* time : ngày lấy dữ liệu *
* created : true/ false , chỉ trả ra bài hát có tạo mv
- Response :
{err : 0 , msg : “” , data : {songs : [] , totalVideoCreateed : 0 , time : “” , totalSong}}
- Ví dụ :
https://api-studio.lizks.com/api/v1/copyright/songs?
ref=SKY&sign=5a0e93852cbee50e4a2512b1&time=20171112&created=true


{ "data":{
"songs":[
{
"id":50441,
"fullName":"NGƯỜI TA NÓI BALLAD VERSION 2017",
"musician":"Nguyễn Hoài Anh",
"singerName":"Ưng Hoàng Phúc",
"totalRecordCreated":2
},
{
"id":48886,
"fullName":"MỘT THỜI ĐÃ XA",
"musician":"Trường Huy",
"singerName":"Thùy Chi",
"totalRecordCreated":1
},
{
"id":9083,
"fullName":"TRÁI TIM BÊN LỀ",
"musician":"Phạm Khải Tuấn",
"singerName":"Bằng Kiều",
"totalRecordCreated":2
},
{
"id":5036,
"fullName":"MÃI MÃI",
"musician":"Chu Minh Kỳ, Hoài An",
"singerName":"Lam Trường",
"totalRecordCreated":2
},
{
"id":2836,
"fullName":"EM SẼ LÀ NGƯỜI RA ĐI",
"musician":"Thái Khang",
"singerName":"Cẩm Ly",
"totalRecordCreated":1
}
],
"totalVideoCreated":8,
"time":"20171112",
"totalSong":5
},
“err”:0,
“message”:”No error”
}