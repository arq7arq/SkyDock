# SkyDock

SkyDock is a cloud-storage backend built as a set of ASP.NET Core microservices. It provides authentication, user-owned storage plans, file upload/download, folder management, media handling, and public/private access controls behind a single API gateway.

The project is designed to run locally with Docker Compose. The compose stack starts the application services plus MySQL, Redis, MongoDB, and MinIO so the full backend can be tested without external infrastructure.

## Features

- API Gateway powered by Ocelot
- User and admin authentication
- JWT/token validation between services
- User profile management
- Storage plan management
- User storage purchase and activation flow
- File upload, download, delete, move, and list operations
- Folder create, list, move, and delete operations
- Public/private storage toggle
- Public download link generation
- Media upload and retrieval
- Health check endpoints for service readiness
- Dockerized local development environment

## Architecture

```mermaid
flowchart TD
    Client[Client / Frontend] --> Gateway[API Gateway]
    Gateway --> IAM[IAM Service]
    Gateway --> Storage[Storage Service]
    Gateway --> Media[Media Service]
    IAM --> MySQL[(MySQL: IAMDb)]
    IAM --> Redis[(Redis)]
    Storage --> MySQL2[(MySQL: StorageDb)]
    Storage --> MinIO[(MinIO)]
    Media --> Mongo[(MongoDB)]
    Media --> MinIO
```

## Services

| Service | Purpose | Local URL |
| --- | --- | --- |
| API Gateway | Routes public requests to backend services | `http://localhost:5000` |
| IAM | Authentication, registration, token checks, user management | `http://localhost:5001` |
| StorageService | User storage plans and file/folder operations | `http://localhost:5003` |
| Media | Media upload and retrieval | `http://localhost:5002` |
| MySQL | Stores IAM and StorageService relational data | `localhost:3306` |
| Redis | IAM cache/session support | `localhost:6379` |
| MongoDB | Media metadata storage | `localhost:27017` |
| MinIO | S3-compatible object storage | `http://localhost:9000` |
| MinIO Console | MinIO web dashboard | `http://localhost:9001` |

## Tech Stack

- C# / ASP.NET Core 6
- Entity Framework Core
- Ocelot API Gateway
- MySQL 8
- Redis 7
- MongoDB 7
- MinIO
- Docker Compose
- Swagger / OpenAPI

## Repository Structure

```text
SkyDock/
├── API-Gatewat/
├── IAM/
├── Media/
├── StorageService/
├── db/mysql-init/
└── docker-compose.yaml
```

> Note: the gateway folder is named `API-Gatewat` in the repository. Keep that spelling unless you also update the Docker Compose build path.

## API Routing

| Gateway Path | Downstream Service |
| --- | --- |
| `/iam/{...}` | IAM service `/api/{...}` |
| `/storage/{...}` | StorageService `/api/{...}` |
| `/media/{...}` | Media service `/api/{...}` |

Example gateway requests:

- `POST http://localhost:5000/iam/auth/user`
- `POST http://localhost:5000/iam/auth/register/user`
- `GET http://localhost:5000/storage/storage/list?userStorageId=1`
- `POST http://localhost:5000/storage/storage/upload?userStorageId=1`
- `GET http://localhost:5000/media/Media/GetMedia?filename=file.jpg`

Swagger:

- IAM: `http://localhost:5001/swagger`
- Media: `http://localhost:5002/swagger`
- StorageService: `http://localhost:5003/swagger`

## Main Endpoints

### IAM

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/user` | Login as a user |
| `POST` | `/api/auth/admin` | Login as an admin |
| `POST` | `/api/auth/register/user` | Register a new user |
| `POST` | `/api/auth/verify/user` | Verify a user |
| `POST` | `/api/auth/checkToken` | Validate a token |
| `POST` | `/api/auth/CheckTokenWithUser` | Validate a token for a specific user |
| `POST` | `/api/user/edit` | Edit user profile |
| `POST` | `/api/user/Avatar` | Update user avatar |
| `GET` | `/api/user/GetAllUsers` | List users |
| `GET` | `/api/user/CheckUserID/{id}` | Check whether a user exists |

### StorageService

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/StorageType/Get` | List storage plans |
| `POST` | `/api/StorageType/Create` | Create a storage plan |
| `POST` | `/api/StorageType/Update` | Update a storage plan |
| `DELETE` | `/api/StorageType/delete` | Delete a storage plan |
| `GET` | `/api/UserStorage/GetUserStorages` | List user storage subscriptions |
| `POST` | `/api/UserStorage/Buy` | Start a storage purchase flow |
| `POST` | `/api/UserStorage/ActiveStorage` | Activate storage after payment verification |
| `POST` | `/api/UserStorage/extendtime` | Extend storage subscription |
| `POST` | `/api/UserStorage/Public-Private` | Toggle public/private access |
| `POST` | `/api/storage/upload` | Upload a file |
| `GET` | `/api/storage/download` | Download a file |
| `DELETE` | `/api/storage` | Delete a file |
| `GET` | `/api/storage/list` | List files |
| `GET` | `/api/storage/usage` | Get storage usage |
| `POST` | `/api/storage/create-folder` | Create a folder |
| `GET` | `/api/storage/folders` | List folders |
| `POST` | `/api/storage/move` | Move or rename a file |
| `POST` | `/api/storage/move-folder` | Move or rename a folder |
| `DELETE` | `/api/storage/delete-folder` | Delete a folder |
| `DELETE` | `/api/storage/Delete-Storage` | Delete a user storage bucket |
| `GET` | `/api/storage/Create-Public-Download` | Generate a public download URL |
| `GET` | `/api/Public/download/{bucket}/{file}` | Download a public file |

### Media

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/Media/save` | Upload a media file |
| `GET` | `/api/Media/GetMedia` | Retrieve a media file |

## Prerequisites

- Docker Desktop or Docker Engine with Docker Compose
- .NET 6 SDK, only needed for running services outside Docker
- Git

## Getting Started

Clone the repository:

```bash
git clone https://github.com/arq7arq/SkyDock.git
cd SkyDock
```

Start the full stack:

```bash
docker compose up --build
```

Open:

- Gateway: `http://localhost:5000`
- IAM Swagger: `http://localhost:5001/swagger`
- Media Swagger: `http://localhost:5002/swagger`
- StorageService Swagger: `http://localhost:5003/swagger`
- MinIO Console: `http://localhost:9001`

Default MinIO credentials:

```text
Username: minioadmin
Password: minioadmin
```

## Configuration

### IAM

```text
ConnectionStrings__Default=Server=mysql;Port=3306;Database=IAMDb;User ID=root;Password=YourStrong!Passw0rd;
Redis__Configuration=redis:6379,abortConnect=false
```

### StorageService

```text
ConnectionStrings__Default=Server=mysql;Port=3306;Database=StorageDb;User=root;Password=YourStrong!Passw0rd;
Minio__Endpoint=http://minio:9000
Minio__AccessKey=minioadmin
Minio__SecretKey=minioadmin
Minio__Bucket=storage
```

### Media

```text
Mongo__ConnectionString=mongodb://mongo:27017
Mongo__Database=MediaDb
Minio__Endpoint=http://minio:9000
Minio__AccessKey=minioadmin
Minio__SecretKey=minioadmin
Minio__Bucket=media
```

## Database Initialization

The MySQL container mounts `db/mysql-init` into `/docker-entrypoint-initdb.d`.

The bootstrap SQL creates:

- `IAMDb`
- `StorageDb`

When IAM and StorageService run in the `Container` environment, they apply Entity Framework migrations automatically on startup.

## Authentication Flow

1. Register a user through IAM.
2. Verify the user.
3. Login to receive a token.
4. Send the token as a Bearer token when using protected storage operations.
5. StorageService validates token ownership by calling IAM before private file operations.

Example:

```http
Authorization: Bearer <token>
```

## Useful Commands

Start:

```bash
docker compose up --build
```

Stop:

```bash
docker compose down
```

Stop and remove volumes:

```bash
docker compose down -v
```

Run a service locally:

```bash
dotnet restore
dotnet run
```

## Development Notes

- Development credentials are currently stored directly in configuration and Docker Compose.
- Move secrets such as database passwords, MinIO credentials, JWT settings, and payment gateway values into environment variables or secret storage before production use.
- The payment flow uses Zarinpal sandbox endpoints.
- Some service names and route casing are inconsistent, so use the exact endpoint casing shown by the controllers or Swagger.
- Generated folders such as `.vs`, `bin`, and `obj` should usually be excluded from source control.
- Add automated tests for authentication, token validation, payment activation, storage ownership checks, and file operations.

## License

No license file is currently included in the repository.