I reviewed the code and ran the Rspec tests.  I also adjusted code in my local repo to make all tests succeed.

My observations:

### app/services/cruncher_service.rb

Method self.create_job has to retry (once) on with failure.  See logic for self.upload_file.   

(this is causing an rspec failure in jobs_controller_spec.rb)

### models/job_cruncher.rb

No change is needed to this model.   However, note that the model is defined as a plain Ruby class, and does not inherit from ActiveRecord.  It does include ActiveModel::Model, but this is to gain model behaviors that are useful in a Rails context.

This model does not inherit from ActiveModel::Model because it does not need to be (not should be) persisted in the DB.  It is not saved.  

So, this means that these files are not needed:
1. spec/factories/job_crunchers.rb
2. the migration file for JobCruncher

### models/job.rb

Method #save! is not differentiating between the creation of a new job and the update of an existing one.  The latter would require adding a method to both CruncherService *and* JobCruncher, so you may want to defer this to another story.  If so, please create that story so we don't forget to do that.

### job_seekers_controller_spec.rb

#### test: "GET #home", it "returns jobs posted since last login" (line 316)

This test fails when all tests in the file are run.  It succeeds it run as a stand-alone test.

This is because when run with other tests it it "inheriting" stubbing that occurred in a prior test.  On line 271, the call to CruncherService '/authenticate' is stubbed.  This stub is still in place when test 316 is run.  However, there is not stub for the '/job/create' service in that test.  So, the test fails.

To fix this, add to the test on line 316 stubs for '/authenticate' and '/job/create'.

### spec/services/job_cruncher_spec.rb

1. Misspelled 'authenticate' in stub.
2. Used 'resultcode' instead of 'resultCode' in 3 stubs of '/job/create'.

