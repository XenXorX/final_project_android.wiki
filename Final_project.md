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
![](https://lh6.googleusercontent.com/7iEKUGuHcxF2Dva-FdfWAnTSSAC8aEbTNTE9nyRhtqEQCIK5hSUaIZQ3QXkaRIjqWHcykcc7IxpXkvs5t1f3=w673-h617-rw)
![](https://lh3.googleusercontent.com/EgM_EPrzRGrX9fC_YbBRn9MvHWvP4jC7CwJagh-bHRiQECjiAAr2ehgZ5XU_J9GUzuBTRN2OujDo_hWUTXs6=w673-h617-rw)
![](https://lh4.googleusercontent.com/0lXHanm3NTpTQrwtkkJkD_2SO8G183xzEQDNO4MZz3dXw3gW2xG7z3mF-KeyyrxGGa3RskhwRAK0bMzK4j2z=w673-h617-rw)
![](https://lh6.googleusercontent.com/NFPnBNm9suyJHpiwJ2_j-ajVYwCCT5gmCAnBxioK_OFotW_ORDc8qVYX6OEkxnQ_Jlno3EfEgvyVipDrIcjr=w673-h617-rw)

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
### ผลการ Test
![](https://lh5.googleusercontent.com/NlRSxBLSM9hUPW6q0HyKC7P-fawwMLj5Ku2f633UX4HGZjfb_2VPnhpW8S3P6d1y3bBPkMvnrTdCVX8WXLle=w1366-h637-rw)
### Link ของไฟล์ APK
https://drive.google.com/a/it.kmitl.ac.th/file/d/1gYuSxRPfWj3ggYM0yVuJxcsHEYBSB6tV/view?usp=sharing
### Link ของ Play Store
https://play.google.com/store/apps/details?id=finalproject.kmitl.chanapat58070024.mymeme