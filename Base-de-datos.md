* users
  * id
  * email
  * first_name
  * last_name
  * password
  * created_at
  * updated_at

* accounts
  * id
  * user_id
  * name
  * description
  * balance
  * currency
  * created_at
  * updated_at

* transactions
  * id
  * account_id
  * date
  * amount
  * balance
  * created_at
  * updated_at

* tags
  * id
  * name
 
* users_tags
  * tag_id
  * user_id

* transactions_tags
  * tag_id
  * transaction_id