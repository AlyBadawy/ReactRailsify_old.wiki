To enable and use UUID as the default ID for models in your project while using `Postgresql`: 

### Create a migration to enable the `UUID` extensions:
- Issue the following command to create a migration:
  ```
  rails g migration EnableUUID
  ```
- This will create a migration file, change the content of the migration file to:
  ```
  class EnableUuid < ActiveRecord::Migration[7.0]
    def change
      enable_extension 'pgcrypto'
    end
  end
  ```

### Use `UUID` by default:
- Change the migrations generator to add `UUID` as the default `ID` type by creating the file `config/initializers/generators.rb` with the following content:
  ```
  Rails.application.config.generators do |g|
    g.orm :active_record, primary_key_type: :uuid
  end
  ```

### Bring back rails `.first` and `.last` methods:
Because we now use UUID instead of an incremental number as the idea, rails may get confused when trying to sort the objects of a given model, and hence we lose the `.first` and `.last` functionality. 

To bring that back, and to sort objects correctly, we will use `created_at` as the column to sort instead of `id`, to do so:
- Add the following line to `app/models/application_record.rb`:
  ```
  self.implicit_order_column = :created_at
  ```
- Run the following command:
  ```
  rails db:drop db:create db:migrate
  ```