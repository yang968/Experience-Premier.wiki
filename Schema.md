# Schema

### `users`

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

### `employees`

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `manager`  | Integer | Foreign Key, Required |
| `employee` | Integer | Foreign Key, Required |
| `date`     | Date    | Required              |

### `companies`

| Name       | Type    | Property                     |
| :--------- | :------ | :--------------------------- |
| `id`       | Integer | Primary Key                  |
| `name`     | String  | Required                     |
| `industry` | Integer | Foreign Key, Required, Bonus |
| `ceo`      | Integer | Foreign Key, Required, Bonus |
| `date`     | Date    | Required                     |

### `industries` (Bonus)

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `name`     | String  | Required              |

### `teams`

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `name`     | String  | Required              |
| `company`  | Integer | Foreign Key, Required |
| `date`     | Date    | Required              |

- [company, name] unique

### `tasks`

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `user`     | Integer | Foreign Key, Required |
| `date`     | Date    | Required              |

- Dependent destroy Data and transcript

### `transcripts`

| Name        | Type    | Property              |
| :---------- | :------ | :-------------------- |
| `id`        | Integer | Primary Key           |
| `transcript`| Text    | Required, Default: "" |

### `taskTranscripts`

| Name        | Type    | Property              |
| :---------- | :------ | :-------------------- |
| `id`        | Integer | Primary Key           |
| `task`      | Integer | Foreign Key, Required |
| `transcript`| Integer | Foreign Key, Required |

### `data` (Individual Data)

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| `id`       | Integer | Primary Key           |
| `task`     | Integer | Foreign Key, Required |
| `results`  | Text    | Required              |

- Find a way to store results
