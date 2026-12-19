<h1 align="center">🌐 RESTful API Practice</h1>

<p align="center">
  Small <b>ASP.NET Core Web API</b> projects, from a first CRUD API on in-memory data to a layered API over SQL Server.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=for-the-badge" alt="ASP.NET Core">
  <img src="https://img.shields.io/badge/SQL%20Server-Stored%20Procedures-CC2927?style=for-the-badge" alt="SQL Server">
  <img src="https://img.shields.io/badge/Docs-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger">
</p>

---

## 💡 The idea

Every project here teaches one step of building a REST API. The first one has no database, so it is only about routes, HTTP methods and status codes. The second one adds layers, a real database and a web page that uses the API. The last two are about sending files: uploading an image and reading it back.

## 📚 The projects

### 1. Students API without a database

Folder: [`CRUD Operation by Restful API without database`](CRUD%20Operation%20by%20Restful%20API%20without%20database)

The students are kept in a list in memory. The API returns all the students, the ones who passed, the ones who failed and the class average, and it can get, add, update and delete one student. A console app calls every endpoint with `HttpClient`, to see the API from the side of the client.

### 2. Students API with layers and SQL Server

Folder: [`CRUD operation for students with restfullApi & more`](CRUD%20operation%20for%20students%20with%20restfullApi%20%26%20more)

The same idea as a real application. It also has teacher accounts and a small website.

```mermaid
flowchart LR
    A[Web page<br/>HTML, CSS, JavaScript] -->|fetch| B[API layer<br/>Controllers]
    B --> C[Business layer<br/>Rules]
    C --> D[Data layer<br/>ADO.NET]
    D --> E[(SQL Server<br/>Stored procedures)]
```

| Method | Route | Description |
|---|---|---|
| `GET` | `api/Students/GetAllStudents` | All students |
| `GET` | `api/Students/GetPassedStudents` | Students who passed |
| `GET` | `api/Students/GetAverageGrade` | Average grade |
| `GET` | `api/Students/GetStudentsWithMaxGrade` | Top students |
| `GET` | `api/Students/GetStudentById/{id}` | One student |
| `POST` | `api/Students/AddStudents` | Add a student |
| `PUT` | `api/Students/UpdateStudent/{id}` | Update a student |
| `PUT` | `api/Students/DeleteStudent` | Delete a student |
| `POST` | `api/Teachers/Register` | Register a teacher |
| `POST` | `api/Teachers/Login` | Teacher login |

### 3. Upload an image

Folder: [`UploadImageToAFolder`](UploadImageToAFolder)

Receives an image and saves it in a folder on the server with a new unique name, so two images never overwrite each other.

### 4. Upload an image and get it back

Folder: [`GetImageFromServer`](GetImageFromServer)

Adds a second endpoint that takes the file name and returns the image with the correct content type, so the browser can show it.

## ▶️ Run locally

1. Open the `.sln` or `.slnx` file of a project in Visual Studio 2022 and press **F5**.
2. Open `/swagger` in the browser to try the endpoints.
3. The second project needs a local `StudentsDB` database with the stored procedures that are used in `StudentDataAccsessLayer`.

---

<p align="center">Built by <a href="https://github.com/MohanadFuad2003">Muhannad Al-Oshaibe</a></p>
