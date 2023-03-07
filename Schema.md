## User(Employee / Employer)
| **property**       | **type**      |
|--------------------|---------------|
| **first_name**     | string        |
| **last_name**      | string        |
| **email**          | string        |
| **phone**          | string        |
| **session_token**  | string        |
| **password_digest**| string        |
| **total_hours**    | number        |
| **location_id**    | Array<number> | 
| **org_id**         | number        |

## Organization
| **property**       | **type**      |
|--------------------|---------------|
| **name**           | string        |
| **id**             | number        |
| **street_address** | string        |
| **state**          | string        |
| **city**           | string        |
| **phone**          | string        |


## Job
| **property**       | **type**      |
|--------------------|---------------|
| **title**          | string        |
| **pay_rate**       | number        |
| **user_id**        | number        |
| **proficiency**    | number        |
| **duty**           | front or back |


## Location
| **property**        |  **type**  |
|---------------------|------------|
| **id**              | number     |
| **address**         | string     |
| **front_minimum**   | number     |
| **back_minimum**    | number     |

## Year
| **property**    |  **type**  |
|-----------------|------------|
| **id**          | number     |
| **location_id** | number     |
| **user_id**     | number     |

## Month
| **property**    |  **type**  |
|-----------------|------------|
| **id**          | number     |
| **name**        | string     |
| **year_id**     | number     |

## Day
| **property**    |  **type**  |
|-----------------|------------|
| **id**          | number     |
| **name**        | string     |
| **month_id**    | number     |

## Preferred-Day
| **property**    |  **type**  |
|-----------------|------------|
| **id**          | number     |
| **name**        | string     |
| **user_id**     | number     |
| **day**         | string     |
| **start**       | datetime   |
| **end**         | datetime   |

## Shift
| **property**    |  **type**  |
|-----------------|------------|
| **id**          | number     |
| **employee_id** | number     |
| **start**       | datetime   |
| **break**       | number     |
| **finish**      | datetime   |
| **day_id**      | number     |


