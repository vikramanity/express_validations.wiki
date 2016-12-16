```Ruby
## example model class demonstrating validation definitions appropriate for this gem

class User < ActiveRecord::Base
  validates_presence_of :first_name, :last_name, :username, :email,
                        :birth_date, :gender, :password,
                        :message => 'cannot be blank'

  validates_length_of :first_name, :last_name,
                      :within => 2..50,
                      :too_short => "requires to be minimum of 2 in length",
                      :too_long => "is too long"

  validates_length_of :username,
                      :within => 2..16,
                      :too_short => "requires to be minimum of 2 in length",
                      :too_long => "is too long"

  validates_format_of :username,
                      :with =>/\A[a-z0-9\-_]+\z/i,
                      :message => "can only have alpha-numeric characters"

  validates_uniqueness_of :username, :message => "has already been taken"

  validates_exclusion_of :username,
                         :in => %w( admin developer legal moderator owner support ),
                         :message => "is reserved"

  validates_length_of :email,
                      :maximum => 30,
                      :message => "is too long"

  validates_format_of :email,
                      :with => /\A[\w+\-.]+@[a-z\d\-]+(\.[a-z]+)*\.[a-z]+\z/i,
                      :message => "is invalid format"

  validates_uniqueness_of :email, :message => "is already present"

  validates_length_of :password,
                      :within => 6..16,
                      :too_short => "requires to be minimum of 6 in length",
                      :too_long => "is too long"

  validates_format_of :password,
                      :with => /\A(?=.*[a-zA-Z])(?=.*[0-9]).{1,}\z/,
                      :message => "must contain a letter and a number"

  validates_confirmation_of :password,
                            :message => "Does not match"

  validates_presence_of :password_confirmation,
                        :message => 'cannot be blank',
                        :unless => lambda{ |user| user.password.blank? }


  include ExpressValidations
end
```