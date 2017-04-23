# How to Connect an External Database Connection to your Local Ruby on Rails Application:

This tutorial is for academical purposes only, you should **NEVER** use your production database on your development and test environments.

## Step 1
Create a database server. I made it on [Amazon Web Services](aws.amazon.com), which has some free options of hosting. For this project, I connected the database on Amazon with the MySQL Workbench on my computer and ran the SQL code to create the tables.

## Step 2
Now that you have your database with all the tables and columns you need, if you already have Ruby and Rails on your computer, just run `$ rails new your_application_name`. This command creates a new rails application with all the dependencies you need. If you don't have it, just follow this [setup for Ubuntu](https://github.com/rubendebest/ruby-on-rails-setup).

## Step 3
Go to your `Gemfile`. Delete the line `gem 'sqlite3'` and add the `gem 'mysql2'` instead. Run `$ bundle install`.

## Step 4
Go to your `database.yml` file.
As long as we're going to use our database in production on local (development environment), make your file look like this:

    default: &default
      adapter: mysql2
      encoding: utf8
      pool: 5
      timeout: 5000
      database: 'your_database_name'
      username: 'root'
      password: 'your_password'
      host: 'your_host_ip'
      port: 3306

    development:
      <<: *default

    test:
      <<: *default

    production:
      <<: *default

** *It's not recommended to use the production database on your development and test environments, we're doing this for this tutorial purposes only* **

## Step 5
Run `$ rails s` on terminal and open `localhost:3000` on your browser. If everything's working, you should see the "Yay! You're on Rails!" default home page. If you go to the terminal, run `$ rails c` to open your rails console and then run `ActiveRecord::Base.connection.tables`, it must return the list of tables on your cloud database.

## Step 6
Run a model and a controller migrations for each table on your database, so you can make insertions, updates, selects and deletes. For the administrator table, for example, we can run `$ rails generate migration Admin name:string email:string password:string` and then `$ rake db:migrate` and `$ rails generate controller Admin`.
It will create the model for Admin, its controller, view and other dependencies.

## Step 7
On your `model/admin.rb` file, make it look like this:

    class Admin < ActiveRecord::Base
      @connection = ActiveRecord::Base.establish_connection
      self.table_name = 'Admin'
      sql = "INSERT INTO Admin(idAdmin, name, email, password)
                               VALUES (1, 'Jane Doe', 'janedoe@rails.com', 'secretpassword');"
      @result = @connection.connection.execute(sql)
    end

If you want to insert something on your database, or like this:

    class Admin < ActiveRecord::Base
      @connection = ActiveRecord::Base.establish_connection
      self.table_name = 'Admin'
      sql = "SELECT * from Admin"
      @result = @connection.connection.execute(sql)
      @result.each(:as => :hash) do |row|
        puts row["email"]
      end
    end

If you want to make a select. (The `puts` command prints the result on your terminal).