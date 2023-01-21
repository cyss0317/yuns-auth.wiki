## User(Employee / Employer)
| **property**       | **type**      |
|--------------------|---------------|
| **first_name**     | string        |
| **last_name**      | string        |
| **email**          | string        |
| **phone**          | string        |
| **total_hours**    | number        |
| **proficiency**    | number        |
| **job_title**      | string        |
| **duty**           | front or back |
| **manager**        | boolean       |
| **employer**       | boolean       |
| **location_id**    | Array<number> | 

## Job
| **property**       | **type**      |
|--------------------|---------------|
| **title**          | string        |
| **pay_rate**       | number        |
| **user_id**        | number        |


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


