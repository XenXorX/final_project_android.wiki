### ความสามารถต่าง ๆ ของ app
* import ภาพจากการถ่ายรูป
* import ภาพจาก Gallery
* สร้างข้อความ
* เปลี่ยนสีของข้อความ
* เปลี่ยนขนาดของข้อความ
* ลบข้อความ
* หมุนภาพ
* save ภาพลงเครื่อง
* share ภาพ
### การออกแบบหน้าจอ หรือ User Interface ในแต่ละหน้าของ app
![](https://lh6.googleusercontent.com/jsh7PFFhUtwUEDxZbZr3e_FeEyXggUXPn3F-Q2MFiZ6mGE01fMlHswsSKckJIqcvErBtWNQBv-9VKzWAEV2G=w1366-h637-rw)
![](https://lh3.googleusercontent.com/zn0ec5gs3kIoUIT1dHArG3U7ty2nUgPRLa3cwOK9Kn4sJ7aub7I0yQq7fZpLJqJESWYos4LqpBMa66OMJ8f_=w1366-h637-rw)
![](https://lh3.googleusercontent.com/Sbd9NSWhXytcW3qilpUKtDghnDVpPNGCMi9Y2bejIOGfOY2qc80E2tGmlQXVRvQrMVQaVHx4KCbE7IPtxwuh=w1366-h637-rw)
![](https://lh4.googleusercontent.com/dO6ETXBXu0D0FlxnB6xyZgJhUP5uvmyjD-EjTMpAN1qb10EIP2B6tfwGXVh9rzCBuOVtR2RWbVeTz2Da3z8T=w1366-h637-rw)

### Intent ที่ใช้งาน
* Camera
request

`photoUri = FileProvider.getUriForFile(mContext, BuildConfig.APPLICATION_ID + ".provider", destination);`

`intent.putExtra(MediaStore.EXTRA_OUTPUT, photoUri);`
* Gallery

request

`intent.setType("image/*");`

`intent.setAction(Intent.ACTION_GET_CONTENT);`

response

`bm = MediaStore.Images.Media.getBitmap(getApplicationContext().getContentResolver(), data.getData());`

* Share
request

`Uri uri = FileProvider.getUriForFile(mContext, BuildConfig.APPLICATION_ID + ".provider", destination);`

`intent.putExtra(Intent.EXTRA_STREAM, uri);`
### Link ของไฟล์ APK
https://drive.google.com/a/it.kmitl.ac.th/file/d/1gYuSxRPfWj3ggYM0yVuJxcsHEYBSB6tV/view?usp=sharing