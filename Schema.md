# Schema

### User

| Name         | Type    | Property                  |
| :----------- | :------ | :--------------------     |
| `id`         | Integer | Primary Key               |
| `email`      | String  | Required, Unique          |
| `password`   | String  | Required, min length: 8   |
| `firstName`  | String  | Required                  |
| `lastName`   | String  | Required                  |
| `company`    | Integer | Foreign Key, Required     |
| `team`       | Integer | Foreign Key, Required     |
| `date`       | Date    | Required                  | 

- Dependent destroy Employees, Team table

### Employee

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `manager`  | Integer | Foreign Key, Required |
| `employee` | Integer | Foreign Key, Required |
| `date`     | Date    | Required              |

### Company

| Name       | Type    | Property                     |
| :--------- | :------ | :--------------------------- |
| `id`       | Integer | Primary Key                  |
| `name`     | String  | Required                     |
| `industry` | Integer | Foreign Key, Required, Bonus |
| `ceo`      | Integer | Foreign Key, Required, Bonus |
| `date`     | Date    | Required                     |

### Industry (Bonus)

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `name`     | String  | Required              |

### Team

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `name`     | String  | Required              |
| `company`  | Integer | Foreign Key, Required |
| `date`     | Date    | Required              |

- [company, name] unique

### Task

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `user`     | Integer | Foreign Key, Required |
| `date`     | Date    | Required              |

- Dependent destroy Data and transcript

### Transcript

| Name        | Type    | Property              |
| :---------- | :------ | :-------------------- |
| `id`        | Integer | Primary Key           |
| `transcript`| Text    | Required, Default: "" |

### Task Transcript

| Name        | Type    | Property              |
| :---------- | :------ | :-------------------- |
| `id`        | Integer | Primary Key           |
| `task`      | Integer | Foreign Key, Required |
| `transcript`| Integer | Foreign Key, Required |

### Data (Individual Data)

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `task`     | Integer | Foreign Key, Required |
| `results`  | Text    | Required              |

- Find a way to store results
