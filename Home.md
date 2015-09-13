Welcome to the paperclip_with_s3_aws wiki!

There are only three step to integrate aws s3 with paperclip gem

Stet:1 

  gem 'aws-sdk', '~> 1.6'

Stet:2

  put your s3 credentials in secrets.yml like 

     s3_bucket_name: *****

     s3_access_key:  *****

     s3_secret_key:  *****

Stet:3

  Access in your model for paperclip gem like

     has_attached_file :image, :styles => { :medium => "300x300>", :thumb => "100x100>" }, 

                       :default_url => "/images/:style/missing.png",

                       :storage => :s3,

                       :s3_credentials => { :bucket => Rails.application.secrets.s3_bucket_name,
                                            :access_key_id => Rails.application.secrets.s3_access_key,       
                                            :secret_access_key => Rails.application.secrets.s3_secret_key
                                          }
 