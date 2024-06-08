# Create Account
Membuat akun

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/signup`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| email      | string | email yang diinput user pada form | required         | 
| password      | string      |   password yang diinput user pada form |  required        |
| username | string     |    username yang diinput user pada form |  required        |

### Contoh Request JSON
```
{
    "email": "yogascan@email.com",
    "password": "password123",
    "username": "yogascan"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST

interface ApiService {
    @FormUrlEncoded
    @POST("signup")
    fun createUser(
        @Field("email") email: String,
        @Field("password") password: String,
        @Field("username") username: String
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val call = apiService.createUser("email@example.com", "password123", "username123")
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| message | string | Pesan konfirmasi ketika berhasil login | 
| uid | string      |   uid dari user |

### Contoh Response
```
{
    "message": "Successfully created new user",
    "uid": "LEpWJ6tS89ZoFbQb57A5tpR33eh2"
}
```

***
# Get Pose List
Mengambil list pose dari database

### URL
`GET https://yogascan-api-s4thmcg45q-et.a.run.app/poses`

### Contoh Request API
```
# Code hanya berupa contoh alur

import retrofit2.http.GET

interface ApiService {
    @FormUrlEncoded
    @GET("poses")
    fun getPoses(): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val call = apiService.getPoses()
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| pose_name| string | nama pose yoga | 
| pose_image| string      |   link gambar pose yoga |
| pose_description | string      |   deskripsi pose yoga |
| pose_benefits | string      |   manfaat dari pose yoga |
| pose_id| string      |   id dari pose|

### Contoh Response
```
{
  "poses": [
    {
      "pose_name": " Updog Pose",
      "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Updog.svg",
      "pose_description": "Lie face down with palms beside your body, under your shoulders. Push your body up using your hands, straighten your arms, lift your chest, and let your legs lift off the floor so only the palms and the tops of the feet touch the floor.",
      "pose_benefits": "Opens the chest, strengthens the arms and wrists, and relieves fatigue and mild depression.",
      "pose_id": "A3WvDIrObgYhlWm0znaN"
    },
    {
      "pose_name": "Plank Pose",
      "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Plank.svg",
      "pose_description": "Start from a crawling position, then straighten your legs back so the body forms a straight line from head to heels. Hands are placed directly under the shoulders, and keep the core tight.",
      "pose_benefits": "Strengthens the core muscles, arms, shoulders, and lower back.",
      "pose_id": "FLk2Yph5cx8aKTDy15KB"
    }
  ]
}
```
***
# Post Favorite
Menyimpan gerakan favorite user

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/favorite`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| pose_id      | string | id dari pose yang di favoritekan user | required         | 

### Contoh Request JSON
```
{
    "pose_id": "A3WvDIrObgYhlWm0znaN"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST

interface ApiService {
    @FormUrlEncoded
    @POST("favorite")
    fun postFavorite(
        @Field("pose_id") pose_id: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val call = apiService.postFavorite("A3WvDIrObgYhlWm0znaN")
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| message | string | Pesan konfirmasi ketika berhasil menyimpan favorite | 

### Contoh Response
```
{
    "message": "Pose added to favorites"
}
```

***
# Get Favorite
Mendapatkan data favorite dari user

### URL
`GET https://yogascan-api-s4thmcg45q-et.a.run.app/favorite`

### Header
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| Authorization      | string | token unik yang didapatkan dari login | required         | 

contoh:
Authorization: Bearer **abc1234dhhds**

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.GET

interface ApiService {
    @FormUrlEncoded
    @GET("favorite")
    fun getFavorite(
        @Header("Authorization") token: String
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val token = "Bearer YOUR_TOKEN_HERE"
val call = apiService.getFavorite(token)
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| favorite | array | Berisi semua data tentang gerakan favorite user | 

### Contoh Response
```
{
    "favorites": [
        {
            "pose_name": "Boat Pose",
            "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Boat.svg",
            "pose_description": "Sit on the floor with legs straight out in front of you. Lift your legs off the floor and keep your thighs parallel. Hands can either hold onto the thighs or be extended forward parallel to the floor. The body forms a 'V' shape.",
            "pose_benefits": "Strengthens the abdominal muscles, spine, and pelvis.",
            "pose_id": "T2uppqa4xSQFejNgVgTM"
        },
        {
            "pose_name": " Updog Pose",
            "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Updog.svg",
            "pose_description": "Lie face down with palms beside your body, under your shoulders. Push your body up using your hands, straighten your arms, lift your chest, and let your legs lift off the floor so only the palms and the tops of the feet touch the floor.",
            "pose_benefits": "Opens the chest, strengthens the arms and wrists, and relieves fatigue and mild depression.",
            "pose_id": "A3WvDIrObgYhlWm0znaN"
        }
    ]
}
```

***
# POST History
Mengirim data history ke database

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/history`

### Header
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| Authorization      | string | token unik yang didapatkan dari login | required         | 

contoh:
Authorization: Bearer **abc1234dhhds**

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| date      | string | current data atau tanggal saat user menyelesaikan sesi | required  | 
| pose_id      | string      |   id dari gerakan yang dilakukan user |  required        |
| result | integer     |  hasil akurasi dari gerakan pengguna |  required        |



### Contoh Request data
```
{
  "date": "2024-01-02T11:39:04Z",
  "pose_id": "T2uppqa4xSQFejNgVgTM",
  "result":80
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST

interface ApiService {
    @FormUrlEncoded
    @POST("favorite")
    fun postHistory(
        @Field("date") date: String,
        @Field("pose_id") pose_id: String,
        @Field("result") result: Int,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val token = "Bearer YOUR_TOKEN_HERE"
val call = apiService.postFavorite("2022-06-17T11:06:50.369Z", "T2uppqa4xSQFejNgVgTM", 0.9121210212)
```
### Response Data
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| Message      | string | menampilkan pesan response | required         | 

### Contoh Response
```
{
  "message": "History entry added successfully"
}
```
***
# GET History 
Mengambil history dari spesifik user

### URL
`GET https://yogascan-api-s4thmcg45q-et.a.run.app/history`

### Header
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| Authorization      | string | token unik yang didapatkan dari login | required         | 

contoh:
Authorization: Bearer **abc1234dhhds**

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.GET

interface ApiService {
    @FormUrlEncoded
    @GET("history")
    fun getHistory(
        @Header("Authorization") token: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val token = "Bearer YOUR_TOKEN_HERE"
val call = apiService.getHistory(token)
```

### Response Parameters
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| Date | string | waktu selesai sesi | 
| result | string      |   hasil prediksi yoga |
| pose_name | string      |   nama pose yoga |
| pose_image | string      |   link gambar pose yoga |
| pose_description| string      |   deskripsi pose yoga |
| pose_benefits| string      |   manfaat dari pose yoga |
| pose_id | string      |   id dari pose|


### Example Response
```
{
  "history": [
    {
      "Date": "2022-06-17T11:06:50.369000+00:00",
      "result": 0.9121210212,
      "pose": {
        "pose_id": "T2uppqa4xSQFejNgVgTM",
        "pose_name": "Boat Pose",
        "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Boat.svg",
        "pose_description": "Sit on the floor with legs straight out in front of you. Lift your legs off the floor and keep your thighs parallel. Hands can either hold onto the thighs or be extended forward parallel to the floor. The body forms a 'V' shape."
      }
    },
    {
      "Date": "2022-06-17T11:06:50.369000+00:00",
      "result": 0.9121210212,
      "pose": {
        "pose_id": "T2uppqa4xSQFejNgVgTM",
        "pose_name": "Boat Pose",
        "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Boat.svg",
        "pose_description": "Sit on the floor with legs straight out in front of you. Lift your legs off the floor and keep your thighs parallel. Hands can either hold onto the thighs or be extended forward parallel to the floor. The body forms a 'V' shape."
      }
    }
  ]
}
```
***
# Post Prediction
Mengirim gambar yang kemudian akan di deteksi oleh model Ai

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/prediction`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| image      | file gambar | frame gambar dari user yang ingin di deteksi | required         | 

### Contoh Request JSON
```
{
    "image": <file gambar>
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST

interface ApiService {
    @FormUrlEncoded
    @POST("prediction")
    fun postPrediction(
        @Part image: MultipartBody.Part
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

image = FILE_GAMBAR
val call = apiService.postPrediction(image)
```

### Contoh Response
```
{
    "data": {
        "confidence": 0.9999932050704956,
        "prediction": "boat"
    },
    "status": {
        "code": 200,
        "message": "Success predicting"
    }
}
```







