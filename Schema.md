# Schema

__User__

| Name       | Type    | Property            |
| :--------- | :------ | :------------------ |
| id         | Integer | Primary Key         |
| email      | String  | Required, Unique    |
| password   | String  | Required, length: 8 |
| first name | String  | Required            |
| last name  | String  | Required            |
| company    | Integer | Foreign Key, Required |
| team       | Integer | Foreign Key, Required |
| date       | Date    | Required            |

- Dependent destroy Employees, Team table

__Employee__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| manager    | Integer | Foreign Key, Required |
| employee   | Integer | Foreign Key, Required |
| date       | Date    | Required              |

__Company__

| Name       | Type    | Property                     |
| :--------- | :------ | :--------------------------- |
| id         | Integer | Primary Key                  |
| name       | String  | Required                     |
| industry   | Integer | Foreign Key, Required, Bonus |
| ceo        | Integer | Foreign Key, Required, Bonus |
| date       | Date    | Required                     |

__Industry (Bonus)__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| name       | String  | Required              |

__Team__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| name       | String  | Required              |
| company    | Integer | Foreign Key, Required |
| date       | Date    | Required              |

[company, name] unique

__Task__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| user       | Integer | Foreign Key, Required |
| date       | Date    | Required              |

- Dependent destroy Data and transcript

__Transcript__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| transcript | Text    | Required, Default: "" |

__Task Transcript__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| task       | Integer | Foreign Key, Required |
| transcript | Integer | Foreign Key, Required |

__Data (Individual Data)__

| Name       | Type    | Property              |
| :--------- | :------ | :-------------------- |
| id         | Integer | Primary Key           |
| task       | Integer | Foreign Key, Required |
| results    | Text    | Required              |

- Find a way to store results
