* user
  * id
  * email
  * first_name
  * last_name
  * password
  * last_login
  * created_at
  * updated_at

* bank_account
  * id
  * user_id
  * name
  * description
  * balance
  * currency
  * created_at
  * updated_at

* transaction
  * id
  * bank_account_id
  * date
  * amount
  * balance
  * created_at
  * updated_at

* tag
  * id
  * name
 
* users_tag
  * tag_id
  * user_id

* transactions_tag
  * tag_id
  * transaction_id