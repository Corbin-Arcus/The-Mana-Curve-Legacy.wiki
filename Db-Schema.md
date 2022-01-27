## `Cards`
| Data field | Data type | Details |
|---	|---	|---    |
| id | int | not null, primary key |
| card_name | varchar | not null |
|  card_image | varchar | not null |
|  mana_cost | varchar | not null |
|  cmc | int | not null |
|  type_line | varchar | not null |
|  oracle_text | varchar | not null |
|  power | int |
|  toughness | int |
|  colors | varchar | not null |
|  color_identity | varchar | not null |
|  legalities | varchar | not null |



## `deck_card`
| Data field | Data type | Details |
|---	|---	|---    |
| card_id  | int | not null, foreign key, primary key |
| deck_id  | int | not null, foreign key, primary key |

## `decks`
| Data field | Data type | Details |
|---	|---	|---    |
| id | int | not null, primary key |
| user_id  | int | not null, foreign key |
| deck_name | varchar | not null |
| deck_format | varchar | not null |

## `Users`
| Data field | Data type | Details |
|---	|---	|---    |
| id | int | not null, primary key |
| user_name | varchar | not null |
|  email | email  | not null |
| password | varchar | not null |





