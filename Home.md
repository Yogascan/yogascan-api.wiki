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
# Login dengan account
Login menggunakan email dan password yang telah dibuat

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/login`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| email      | string | email yang diinput user pada form | required         | 
| password      | string      |   password yang diinput user pada form |  required        |

### Contoh Request JSON
```
{
    "email": "yogascan@email.com",
    "password": "password123",
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST

interface ApiService {
    @FormUrlEncoded
    @POST("login")
    fun login(
        @Field("email") email: String,
        @Field("password") password: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val call = apiService.login("email@example.com", "password123")
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| uid | string      |   uid dari user yang perlu disimpan di shared preference |

### Contoh Response
```
{
    # Valuenya disimpan di shared preference
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
}
```

***

# Get All Pose List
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

val call = apiService.getPoses(uid)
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
# Get Pose by ID
Mengambil pose berdasarkan ID dari database

### URL
`GET https://yogascan-api-s4thmcg45q-et.a.run.app/pose/FLk2Yph5cx8aKTDy15KB`

Contoh:
`https://yogascan-api-s4thmcg45q-et.a.run.app/pose/FLk2Yph5cx8aKTDy15KB`

### Contoh Request API
```
# Code hanya berupa contoh alur

import retrofit2.http.GET

interface ApiService {
    @FormUrlEncoded
    @GET("poses")
    fun getPosesbyId(): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val call = apiService.getPosesbyId(uid)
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
    "pose": {
        "pose_name": "Plank Pose",
        "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Plank.svg",
        "pose_description": "Start from a crawling position, then straighten your legs back so the body forms a straight line from head to heels. Hands are placed directly under the shoulders, and keep the core tight.",
        "pose_benefits": "Strengthens the core muscles, arms, shoulders, and lower back.",
        "pose_id": "FLk2Yph5cx8aKTDy15KB"
    }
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
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 
| pose_id      | string | id dari pose yang di favoritekan user | required         | 

### Contoh Request JSON
```
{
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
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
        @Field("uid") uid: String,
        @Field("pose_id") pose_id: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.postFavorite(uid, "A3WvDIrObgYhlWm0znaN")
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
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/favorites`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 

### Contoh Request JSON
```
{
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST

interface ApiService {
    @FormUrlEncoded
    @POST("favorites")
    fun getFavorite(
        @Field("uid") uid: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.getFavorite(uid)
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| favorites | array | Berisi semua data tentang gerakan favorite user | 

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
# Delete Favorite
Menghapus gerakan dari favorite user

### URL
`DELETE https://yogascan-api-s4thmcg45q-et.a.run.app/favorite`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 
| pose_id      | string | id dari pose yang di favoritekan user | required         | 

### Contoh Request JSON
```
{
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
    "pose_id": "A3WvDIrObgYhlWm0znaN"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.DELETE

interface ApiService {
    @FormUrlEncoded
    @DELETE("favorite")
    fun deleteFavorite(
        @Field("uid") uid: String,
        @Field("pose_id") pose_id: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.deleteFavorite(uid, "A3WvDIrObgYhlWm0znaN")
```

### Response Data
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| message | string | Pesan konfirmasi ketika berhasil menyimpan favorite | 

### Contoh Response
```
{
    "message": "Pose removed from favorites"
}
```

***
# POST History
Mengirim data history ke database


### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 
| pose_id      | string      |   id dari gerakan yang dilakukan user |  required        |
| result | integer     |  hasil akurasi dari gerakan pengguna |  required        |


### Contoh Request data
```
{
  "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1",
  "pose_id": "T2uppqa4xSQFejNgVgTM",
  "result": 0.901209912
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
        @Field("uid") uid: String,
        @Field("pose_id") pose_id: String,
        @Field("result") result: Int,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.postHistory(uid, "T2uppqa4xSQFejNgVgTM", 0.9121210212)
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
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/histories`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 

### Contoh Request JSON
```
{
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST 

interface ApiService {
    @FormUrlEncoded
    @POST("histories")
    fun getHistory(
        @Field("uid") uid: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.getHistory(uid)
```

### Response Parameters
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| date | string | waktu selesai sesi | 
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
            "date": "2024-06-09T20:55:58.448317",
            "result": 0.901209912,
            "pose": {
                "pose_id": "T2uppqa4xSQFejNgVgTM",
                "pose_name": "Boat Pose",
                "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Boat.svg",
                "pose_description": "Sit on the floor with legs straight out in front of you. Lift your legs off the floor and keep your thighs parallel. Hands can either hold onto the thighs or be extended forward parallel to the floor. The body forms a 'V' shape."
            }
        },
        {
            "date": "2024-06-09T20:56:09.465744",
            "result": 0.829392382,
            "pose": {
                "pose_id": "T2uppqa4xSQFejNgVgTM",
                "pose_name": "Boat Pose",
                "pose_image": "https://storage.googleapis.com/yogascan-bucket/5%20GERAKAN%20YOGA%20(SVG)/Boat.svg",
                "pose_description": "Sit on the floor with legs straight out in front of you. Lift your legs off the floor and keep your thighs parallel. Hands can either hold onto the thighs or be extended forward parallel to the floor. The body forms a 'V' shape."
            }
        },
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
***
# GET User
Mengambil data user berdasarkan uid

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/user`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 

### Contoh Request JSON
```
{
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.POST 

interface ApiService {
    @FormUrlEncoded
    @POST("user")
    fun getUser(
        @Field("uid") uid: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.getHistory(uid)
```

### Response Parameters
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| email | string | email dari user | 
| username | string      |   username dari user |
| profile_picture | string      |   foto profile dari user |

### Example Response
```
{
    "email": "adhi@faiz.com",
    "username": "Adhi",
    "profile_picture": "https://storage.googleapis.com/yogascan-bucket/profile-picture/8GdZSTeHBiaHCjVxDrCO0q7vY0i1/Screenshot%202024-06-12%20123740.png"
}
```
***
# Change Profile Picture
Mengganti profile picture dari user

### URL
`POST https://yogascan-api-s4thmcg45q-et.a.run.app/update-picture`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format form-data
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| profile_picture | file gambar | gambar yang ingin digunakan sebagai foto profile | required         | 
| uid | text/string | id dari user yang telah disimpan di shared preference | required         | 


### Contoh Request form data
```
profile_picture = <file_gambar>
uid = hc1Txto8SpZlnqSMn5lp5hfBwn72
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
        @Field ("uid") uid: string
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

image = FILE_GAMBAR
val call = apiService.postPrediction(image, uid)
```

### Contoh Response
```
{
    "message": "Profile picture updated successfully",
    "profile_picture": "https://storage.googleapis.com/yogascan-bucket/profile-picture/LEpWJ6tS89ZoFbQb57A5tpR33eh2/Screenshot%202024-06-14%20151400.png"
}
```
***
# DELETE Account User
Menghapus akun user berdasarkan uid

### URL
`DELETE https://yogascan-api-s4thmcg45q-et.a.run.app/delete-account`

### Request Data
Data yang perlu dikirimkan ke API menggunakan format JSON
| Parameter        | Tipe Data           | Deskripsi  | Requirement Type         |
| ------------- |-------------| -----| -----   |
| uid      | string | id dari user yang telah disimpan di shared preference | required         | 

### Contoh Request JSON
```
{
    "uid": "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
}
```

### _Contoh Request API_
```
# Code hanya berupa contoh alur

import retrofit2.http.DELETE

interface ApiService {
    @FormUrlEncoded
    @DELETE("delete-account")
    fun deleteAccount(
        @Field("uid") uid: String,
    ): Call<ApiResponse>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://yogascan-api-s4thmcg45q-et.a.run.app/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

# uid dari shared preference
val uid = "8GdZSTeHBiaHCjVxDrCO0q7vY0i1"
val call = apiService.getHistory(uid)
```

### Response Parameters
| Parameter        | Tipe Data           | Deskripsi  |
| ------------- |-------------| -----|
| message | string      | pesan konfirmasi jika akun telah berhasil terhapus |

### Example Response
```
{
    "message": "Account has been successfully deleted"
}
```
***
# Log Out
### Mekanisme Log out cukup hapus data uid di shared preference kemudian arahkan user ke menu login





