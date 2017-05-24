`2017-05-24 04:56:50.272 +0900: Embulk v0.8.18
2017-05-24 04:56:53.094 +0900 [INFO] (0001:transaction): Loaded plugin embulk-input-mysql (0.8.2)
2017-05-24 04:56:58.332 +0900 [INFO] (0001:transaction): Loaded plugin embulk-output-bigquery (0.4.3)
2017-05-24 04:56:58.455 +0900 [INFO] (0001:transaction): Fetch size is 10000. Using server-side prepared statement.
2017-05-24 04:56:58.994 +0900 [INFO] (0001:transaction): Using local thread executor with max_threads=8 / output tasks 4 = input tasks 1 * 4
2017-05-24 04:56:59.044 +0900 [INFO] (0001:transaction): embulk-output-bigquery: Create dataset... foo:hoge_prod
2017-05-24 04:57:00.351 +0900 [INFO] (0001:transaction): embulk-output-bigquery: Create table... foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present
2017-05-24 04:57:01.527 +0900 [INFO] (0001:transaction): embulk-output-bigquery: Create table... foo:hoge_prod.user_limited_present
2017-05-24 04:57:02.401 +0900 [INFO] (0001:transaction): {done:  0 / 1, running: 0}
2017-05-24 04:57:02.575 +0900 [INFO] (0020:task-0000): Fetch size is 10000. Using server-side prepared statement.
2017-05-24 04:57:02.654 +0900 [INFO] (0020:task-0000): SQL: SELECT * FROM `user_limited_present` WHERE updated_date >= '2017-05-23 04:03:00' AND updated_date <= '2017-05-23 04:02:59' + interval 1 day
2017-05-24 04:57:06.113 +0900 [INFO] (0020:task-0000): > 3.45 seconds
2017-05-24 04:57:06.241 +0900 [INFO] (embulk-output-executor-0): embulk-output-bigquery: create /tmp/temp_hoge_prod_user_limited_present_.4866.5932.gz
2017-05-24 04:57:06.284 +0900 [INFO] (embulk-output-executor-1): embulk-output-bigquery: create /tmp/temp_hoge_prod_user_limited_present_.4866.5934.gz
2017-05-24 04:57:06.298 +0900 [INFO] (0020:task-0000): Fetched 500 rows.
2017-05-24 04:57:06.346 +0900 [INFO] (embulk-output-executor-2): embulk-output-bigquery: create /tmp/temp_hoge_prod_user_limited_present_.4866.5936.gz
2017-05-24 04:57:06.375 +0900 [INFO] (embulk-output-executor-3): embulk-output-bigquery: create /tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz
2017-05-24 04:57:06.385 +0900 [INFO] (0020:task-0000): Fetched 1,000 rows.
2017-05-24 04:57:07.254 +0900 [INFO] (0020:task-0000): Fetched 2,000 rows.
2017-05-24 04:57:08.407 +0900 [INFO] (0020:task-0000): Fetched 4,000 rows.
2017-05-24 04:57:10.286 +0900 [INFO] (0020:task-0000): Fetched 8,000 rows.
2017-05-24 04:57:12.120 +0900 [INFO] (0020:task-0000): Fetched 16,000 rows.
2017-05-24 04:57:14.461 +0900 [INFO] (0020:task-0000): Fetched 32,000 rows.
2017-05-24 04:57:15.746 +0900 [INFO] (0001:transaction): {done:  1 / 1, running: 0}
2017-05-24 04:57:15.762 +0900 [INFO] (Ruby-0-Thread-1: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job starting... job_id:[embulk_load_job_5f8e7289-44c3-4f2c-b6a2-c1c88ba97eb8] /tmp/temp_hoge_prod_user_limited_present_.4866.5932.gz => foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present
2017-05-24 04:57:15.780 +0900 [INFO] (Ruby-0-Thread-4: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job starting... job_id:[embulk_load_job_6ce0baa5-875d-4914-81f1-4612ca727e5b] /tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz => foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present
2017-05-24 04:57:15.780 +0900 [INFO] (Ruby-0-Thread-3: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job starting... job_id:[embulk_load_job_b8a89620-3bc9-4fbd-9230-edfdc88ab2d1] /tmp/temp_hoge_prod_user_limited_present_.4866.5936.gz => foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present
2017-05-24 04:57:15.782 +0900 [INFO] (Ruby-0-Thread-2: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job starting... job_id:[embulk_load_job_a54151c0-14d3-4baa-bfe5-0049e3545fff] /tmp/temp_hoge_prod_user_limited_present_.4866.5934.gz => foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present
2017-05-24 04:57:25.425 +0900 [INFO] (Ruby-0-Thread-3: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job checking... job_id:[embulk_load_job_b8a89620-3bc9-4fbd-9230-edfdc88ab2d1] elapsed_time:0.0sec status:[RUNNING]
2017-05-24 04:57:26.349 +0900 [INFO] (Ruby-0-Thread-2: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job checking... job_id:[embulk_load_job_a54151c0-14d3-4baa-bfe5-0049e3545fff] elapsed_time:0.0sec status:[RUNNING]
2017-05-24 04:57:29.287 +0900 [INFO] (Ruby-0-Thread-1: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job checking... job_id:[embulk_load_job_5f8e7289-44c3-4f2c-b6a2-c1c88ba97eb8] elapsed_time:0.0sec status:[RUNNING]
2017-05-24 04:57:35.987 +0900 [INFO] (Ruby-0-Thread-3: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job completed... job_id:[embulk_load_job_b8a89620-3bc9-4fbd-9230-edfdc88ab2d1] elapsed_time:10.562sec status:[DONE]
2017-05-24 04:57:35.988 +0900 [INFO] (Ruby-0-Thread-3: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job response... job_id:[embulk_load_job_b8a89620-3bc9-4fbd-9230-edfdc88ab2d1] response.statistics:{:creation_time=>"1495569444943", :start_time=>"1495569445182", :end_time=>"1495569446803", :load=>{:input_file_bytes=>"2540554", :output_bytes=>"1474662", :output_rows=>"10308", :input_files=>"1"}}
2017-05-24 04:57:36.872 +0900 [INFO] (Ruby-0-Thread-2: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job completed... job_id:[embulk_load_job_a54151c0-14d3-4baa-bfe5-0049e3545fff] elapsed_time:10.523sec status:[DONE]
2017-05-24 04:57:36.873 +0900 [INFO] (Ruby-0-Thread-2: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job response... job_id:[embulk_load_job_a54151c0-14d3-4baa-bfe5-0049e3545fff] response.statistics:{:creation_time=>"1495569445853", :start_time=>"1495569446140", :end_time=>"1495569448003", :load=>{:input_file_bytes=>"2595306", :output_bytes=>"1512971", :output_rows=>"10514", :input_files=>"1"}}
2017-05-24 04:57:39.782 +0900 [INFO] (Ruby-0-Thread-1: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job completed... job_id:[embulk_load_job_5f8e7289-44c3-4f2c-b6a2-c1c88ba97eb8] elapsed_time:10.496sec status:[DONE]
2017-05-24 04:57:39.783 +0900 [INFO] (Ruby-0-Thread-1: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: Load job response... job_id:[embulk_load_job_5f8e7289-44c3-4f2c-b6a2-c1c88ba97eb8] response.statistics:{:creation_time=>"1495569448742", :start_time=>"1495569449105", :end_time=>"1495569450716", :load=>{:input_file_bytes=>"2604116", :output_bytes=>"1511994", :output_rows=>"10545", :input_files=>"1"}}
2017-05-24 04:58:58.516 +0900 [ERROR] (Ruby-0-Thread-4: /home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:144): embulk-output-bigquery: insert_job(foo, {:job_reference=>{:project_id=>"foo", :job_id=>"embulk_load_job_6ce0baa5-875d-4914-81f1-4612ca727e5b"}, :configuration=>{:load=>{:destination_table=>{:project_id=>"foo", :dataset_id=>"hoge_prod", :table_id=>"LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present"}, :schema=>{:fields=>[{:name=>"user_limited_present_id", :type=>"INTEGER"}, {:name=>"user_id", :type=>"INTEGER"}, {:name=>"item_type", :type=>"INTEGER"}, {:name=>"item_id", :type=>"INTEGER"}, {:name=>"item_num", :type=>"INTEGER"}, {:name=>"entered_datetime", :type=>"TIMESTAMP"}, {:name=>"entered_reason_id", :type=>"INTEGER"}, {:name=>"entered_reason_text", :type=>"STRING"}, {:name=>"received_flag", :type=>"INTEGER"}, {:name=>"receive_datetime", :type=>"TIMESTAMP"}, {:name=>"expiration_datetime", :type=>"TIMESTAMP"}, {:name=>"created_date", :type=>"TIMESTAMP"}, {:name=>"updated_date", :type=>"TIMESTAMP"}]}, :write_disposition=>"WRITE_APPEND", :source_format=>"CSV", :max_bad_records=>0, :field_delimiter=>",", :encoding=>"UTF-8", :ignore_unknown_values=>false, :allow_quoted_newlines=>true}}}, {:upload_source=>"/tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz", :content_type=>"application/octet-stream"}), response:{:status_code=>409, :message=>"duplicate: Already Exists: Job foo:embulk_load_job_6ce0baa5-875d-4914-81f1-4612ca727e5b", :error_class=>Google::Apis::ClientError}
2017-05-24 04:58:58.526 +0900 [INFO] (0001:transaction): embulk-output-bigquery: Delete table... foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present
2017-05-24 04:58:59.804 +0900 [INFO] (0001:transaction): embulk-output-bigquery: delete /tmp/temp_hoge_prod_user_limited_present_.4866.5932.gz
2017-05-24 04:58:59.805 +0900 [INFO] (0001:transaction): embulk-output-bigquery: delete /tmp/temp_hoge_prod_user_limited_present_.4866.5934.gz
2017-05-24 04:58:59.806 +0900 [INFO] (0001:transaction): embulk-output-bigquery: delete /tmp/temp_hoge_prod_user_limited_present_.4866.5936.gz
2017-05-24 04:58:59.807 +0900 [INFO] (0001:transaction): embulk-output-bigquery: delete /tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz
org.embulk.exec.PartialExecutionException: org.jruby.exceptions.RaiseException: (Error) failed to load /tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz to foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present, response:{:status_code=>409, :message=>"duplicate: Already Exists: Job foo:embulk_load_job_6ce0baa5-875d-4914-81f1-4612ca727e5b", :error_class=>Google::Apis::ClientError}
	at org.embulk.exec.BulkLoader$LoaderState.buildPartialExecuteException(org/embulk/exec/BulkLoader.java:373)
	at org.embulk.exec.BulkLoader.doRun(org/embulk/exec/BulkLoader.java:591)
	at org.embulk.exec.BulkLoader.access$000(org/embulk/exec/BulkLoader.java:33)
	at org.embulk.exec.BulkLoader$1.run(org/embulk/exec/BulkLoader.java:389)
	at org.embulk.exec.BulkLoader$1.run(org/embulk/exec/BulkLoader.java:385)
	at org.embulk.spi.Exec.doWith(org/embulk/spi/Exec.java:25)
	at org.embulk.exec.BulkLoader.run(org/embulk/exec/BulkLoader.java:385)
	at org.embulk.EmbulkEmbed.run(org/embulk/EmbulkEmbed.java:180)
	at java.lang.reflect.Method.invoke(java/lang/reflect/Method.java:498)
	at org.jruby.javasupport.JavaMethod.invokeDirectWithExceptionHandling(org/jruby/javasupport/JavaMethod.java:453)
	at org.jruby.javasupport.JavaMethod.invokeDirect(org/jruby/javasupport/JavaMethod.java:314)
	at RUBY.run(/home/ec2-user/.embulk/bin/embulk!/embulk/runner.rb:84)
	at RUBY.run(/home/ec2-user/.embulk/bin/embulk!/embulk/command/embulk_run.rb:307)
	at RUBY.<main>(/home/ec2-user/.embulk/bin/embulk!/embulk/command/embulk_main.rb:2)
	at org.jruby.Ruby.runInterpreter(org/jruby/Ruby.java:850)
	at org.jruby.Ruby.loadFile(org/jruby/Ruby.java:2976)
	at org.jruby.RubyKernel.requireCommon(org/jruby/RubyKernel.java:963)
	at org.jruby.RubyKernel.require(org/jruby/RubyKernel.java:956)
	at org.jruby.RubyKernel$INVOKER$s$1$0$require19.call(org/jruby/RubyKernel$INVOKER$s$1$0$require19.gen)
	at RUBY.(root)(uri:classloader:/META-INF/jruby.home/lib/ruby/stdlib/rubygems/core_ext/kernel_require.rb:1)
	at home.ec2_minus_user.$_dot_embulk.bin.embulk.embulk.command.embulk_bundle.invokeOther66:require(home/ec2_minus_user/$_dot_embulk/bin/embulk/embulk/command/file:/home/ec2-user/.embulk/bin/embulk!/embulk/command/embulk_bundle.rb:51)
	at home.ec2_minus_user.$_dot_embulk.bin.embulk.embulk.command.embulk_bundle.<main>(file:/home/ec2-user/.embulk/bin/embulk!/embulk/command/embulk_bundle.rb:51)
	at java.lang.invoke.MethodHandle.invokeWithArguments(java/lang/invoke/MethodHandle.java:627)
	at org.jruby.Ruby.runScript(org/jruby/Ruby.java:834)
	at org.jruby.Ruby.runNormally(org/jruby/Ruby.java:749)
	at org.jruby.Ruby.runNormally(org/jruby/Ruby.java:767)
	at org.jruby.Ruby.runFromMain(org/jruby/Ruby.java:580)
	at org.jruby.Main.doRunFromMain(org/jruby/Main.java:425)
	at org.jruby.Main.internalRun(org/jruby/Main.java:313)
	at org.jruby.Main.run(org/jruby/Main.java:242)
	at org.jruby.Main.main(org/jruby/Main.java:204)
	at org.embulk.cli.Main.main(org/embulk/cli/Main.java:23)
Caused by: org.jruby.exceptions.RaiseException: (Error) failed to load /tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz to foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present, response:{:status_code=>409, :message=>"duplicate: Already Exists: Job foo:embulk_load_job_6ce0baa5-875d-4914-81f1-4612ca727e5b", :error_class=>Google::Apis::ClientError}
	at RUBY.block in load(/home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:227)
	at RUBY.with_job_retry(/home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:54)
	at RUBY.load(/home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:160)
	at RUBY.block in load_in_parallel(/home/ec2-user/.embulk/jruby/2.3.0/gems/embulk-output-bigquery-0.4.3/lib/embulk/output/bigquery/bigquery_client.rb:148)

Error: org.jruby.exceptions.RaiseException: (Error) failed to load /tmp/temp_hoge_prod_user_limited_present_.4866.5938.gz to foo:hoge_prod.LOAD_TEMP_35b2bb27_53a4_4f92_b8d6_71cb0d49c535_user_limited_present, response:{:status_code=>409, :message=>"duplicate: Already Exists: Job foo:embulk_load_job_6ce0baa5-875d-4914-81f1-4612ca727e5b", :error_class=>Google::Apis::ClientError}
Build step 'Execute shell' marked build as failure
Sending e-mails to: xxxx@xxxx
Warning: you have no plugins providing access control for builds, so falling back to legacy behavior of permitting any downstream builds to be triggered
Triggering a new build of hoge_prod-user_level_search_target
Finished: FAILURE
`