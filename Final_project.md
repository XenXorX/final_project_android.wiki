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
![](https://drive.google.com/uc?export=view&id=1dYkeoqNB4zLMKUgALrPICKJ0Afbo97xZ)
![](https://drive.google.com/uc?export=view&id=1hgyamcnzoPEetSidF8LErY-GV1bevhR1)
![](https://drive.google.com/uc?export=view&id=1sqDobR5LnUnuYfHGoS4hYIM1krBMTjol)
![](https://drive.google.com/uc?export=view&id=16bqaR_F6wMk2AqQWUq27LJuc_IQpQgyk)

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
### Video
https://youtu.be/E1M_1B7sZPQ
### Link ของไฟล์ APK
https://drive.google.com/a/it.kmitl.ac.th/file/d/1gYuSxRPfWj3ggYM0yVuJxcsHEYBSB6tV/view?usp=sharing
### ผลการ Test
![](https://drive.google.com/uc?export=view&id=1L79HH7m8mmVVtHEMYOxts7EycLxB1nhw)
### Link ของ Play Store
https://play.google.com/store/apps/details?id=finalproject.kmitl.chanapat58070024.mymeme