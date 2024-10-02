# API Data Types
Data Transfer Objects

### CredentialsDto
``` javascript
{
  username: string,
  password: string
}
```

### ProfileDto
``` javascript
{
  firstname: string,
  lastname: string,
  email:string,
  phone: string
}
```

### BasicUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string
}
```

### FullUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string,
  companies: [CompanyDto],
  teams: [TeamDto]
}
```

### UserRequestDto
``` javascript
{
  credentials: CredentialsDto,
  profile: ProfileDto,
  isAdmin: boolean,
}
```

### CreateUserDto
``` javascript
{
  credentials: CredentialsDto,
  user: UserRequestDto,
  companyId: Long
}
```

### TeamDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  users: [BasicUserDto],
  projectCount: int
}
```

### TeamRequestDto
``` javascript
{
  credentials: CredentialsDto,
  name: string,
  description: string,
  teammateIds: [Long],
  companyId: Long
}
```

### CompanyDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  teams: [TeamDto],
  users: [BasicUserDto]
}
```

### AnnouncementDto
``` javascript
{
  id: long,
  date: timestamp,
  title: string,
  message: string,
  author: BasicUserDto
}
```

### ProjectRequestDto
``` javascript
{
  name: string,
  description: string,
  active: boolean
}
```

### ProjectResponseDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  active: boolean,
  team: TeamDto
}
```

---

# API Endpoints

---

# User/Team Endpoints

### `POST users/login`
Logs a user into the application. If any required fields are missing or the `credentials` passed in do not match those of an active user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
['CredentialsDto']
```

#### Response
``` javascript
['FullUserDto']
```

### `GET users`
Retrieves a list of all users in the system. This endpoint requires an admin username and password via basic HTTP authentication.

#### Response
``` javascript
['List<BasicUserDto>']
```
### `POST users/create`
Creates a new user. This endpoint requires admin credentials.

#### Request
``` javascript
['CreateUserDto']
```
#### Response
``` javascript
['BasicUserDto']
```

### `GET company/{id}/users`
Retrieves a list of all active users that work for the given company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['Set<FullUserDto>']
```

### `GET company/{id}/teams`
Retrieves a list of all non-deleted teams for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['Set<TeamDto>']
```

### `POST team/create`
Creates a new team that is assigned to a company. This endpoint requires admin credentials.

#### Request
``` javascript
['TeamRequestDto']
```

#### Response
``` javascript
['TeamDto']
```

---

# Project Endpoints

### `GET company/{id}/teams/{id}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['Set<ProjectResponseDto>']
```

### `GET company/{companyId}/teams/{teamId}/projects/{projectId}`
Retrieves a specific project for the provided company's team. If the company id, team id, or project id provided do not match an active company, team, or project in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectResponseDto']
```

### `POST company/{companyId}/teams/{teamId}/projects`
Creates a new project for the specified company's team.

#### Request
``` javascript
['ProjectRequestDto']
```

### Response
``` javascript
['ProjectResponseDto']
```
### `PATCH company/{companyId}/teams/{teamId}/projects/{projectId}/edit`
Updates an existing project for the specified company's team.

#### Request
``` javascript
['ProjectRequestDto']
``` 
#### Response
``` javascript
['ProjectResponseDto']
```

---

# Announcements Endpoints

### `GET company/{id}/announcements`
Retrieves a list of all non-deleted announcements for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['AnnouncementDto']
```
### `GET /announcements`
Retrieves all announcements across all companies.

#### Response
``` javascript
['Set<AnnouncementDto>']
```

### `POST /announcements/company/{companyId}`
Creates a new announcement for the specified company. The announcement author must be an active admin user of the company.

#### Request
``` javascript
[`AnnouncementDto`]
```
#### Response
```javascript
[`AnnouncementDto`]
```

### `GET /announcements/company/{companyId}`
Retrieves all announcements for the specified company.

#### Response
``` javascript
[`Set<AnnouncementDto>`]
```

### `GET /announcements/company/{companyId}/user/{userId}/isAdmin`
Checks if the specified user is an admin for the given company.

#### Response
``` javascript
[`boolean`]
```

### `GET /announcements/company/{companyId}/user/{userId}/role`
Retrieves the role of the specified user for the given company. The role can be either "ADMIN" or "WORKER".

#### Response
``` javascript
[`String`]
```