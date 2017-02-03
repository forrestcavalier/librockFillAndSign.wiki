# awsFillAndSign wiki

## Topics:
* Basic Command-line Operation with Examples
* Details on providing credentials
* Details on percent-encoding
* Customizing templates
* Customizing the set of built-in templates
* Troubleshooting

## Basic Command-line Operation with Examples
awsFillAndSign helps you develop software systems that use the Amazon Web Services API. It fills a parameterized-template using your specific values, and then signs it using your AWS credentials. (It makes it easy to use CURL or other SSL client to make the request.)

### Why choose awsFillAndSign instead of the Amazon C++ SDK?
* awsFillAndSign is much more compact (about 1350 sloc in C compared to tens of thousands of lines in the AWS javascript SDK.) 
* It is self-contained. (There are no dependencies outside of libc. Unlike other AWS command line tools, it does not depend on python, ruby, perl etc.)
* Easy to compile (the AWS C++ SDK needs > 1GB of RAM to build.) It is portable to Windows/Linux/BSD/etc.  It is in C, not C++, but it is compatible with C++. It does not use exceptions, and it does not pollute the global namespace.
* Easy to audit, easy to understand.
* Easy to customize. (You can include only the built-in templates that you need for example.)

## An Example Use
Here is an example using the built-in template ``aws-s3-list.curl``.  (awsFillAndSign has many built-in templates, use the ``--list`` command. You can author and generate your own, too, and then build them in, or store them in a file and use ``--from-file`` on the command line.)
```
@//aws-s3-list.curl
@// TEMPLATE FOR:  AWS S3 GET Bucket (List Objects) Version 2, with prefix
@// REST API DOCS: http://docs.aws.amazon.com/AmazonS3/latest/API/v2-RESTBucketGET.html
@//
@// TEMPLATE REVISION:    2016-11-26 by MIB SOFTWARE, INC
@// TEMPLATE LICENSE:     MIT (Free/Open source, No Warranty)
@// TEMPLATE PARAMETERS:
@//   @1_bucket@ - The bucket name
@//   @2_prefix@ - The prefix= query parameter
@//
@// (Before using CURL, use awsFillAndSign by MIB SOFTWARE to fill the
@// template, strip comments, and add headers for AWS Signature version 4.)
@//
@//.default.AWS_SERVICE_NAME=s3
url="https://@1_bucket@.s3.amazonaws.com/?prefix=@2_prefix@&list-type=2@peQueryExtra@"
header = "Host: @1_bucket@.s3.amazonaws.com"
```

To see the list of built-in templates, use
<pre>awsFillAndSign --list</pre>

To work, awsFillAndSign must use your AWS credentials: a key, a secret, and a region. A good way to provide credentials is to use environment variables. <aside>(Instead of environment variables You can provide the key and secret on the input if you use the ``--read-key`` flag. Want other ways? Modify the source code. The workhorse function is easy to use as a library function and it takes an argv style input.)</aside>

This template takes 2 required parameters: bucket and prefix.  You provide these on the command line, and awsFillAndSign inserts them (percent-encoded if necessary.) <aside>(The AWS documentation describes optional parameters which you could place in peQueryExtra.)</aside>

Using example credentials (x and y), you can run these commands:
```
echo x,y >credentials.csv
export AWS_DEFAULT_REGION=us-east-1
awsFillAndSign <credentials.csv --read-key aws-s3-list.curl bucketname path-prefix
```
(This works in the Windows shell, too when you use "set" instead of "export").

awsFillAndSign produces the following output:
```
url="https://bucketname.s3.amazonaws.com/?prefix=path-prefix&list-type=2&max-keys=2"
header = "Host: bucketname.s3.amazonaws.com"
header = "x-amz-content-sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
header = "Authorization:AWS4-HMAC-SHA256 Credential=x/20170203/us-east-1/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=d824f8362990f735a277b74c7c7e9bf396c0e00740f7a5c78b8e138f1888dbe4"
header = "X-Amz-Date:20170203T175044Z"
```

Notice that the comments were stripped, necessary headers were added, including the timestamp, and it is ready to run with CURL. (Of course, with example credentials, and a date in the past, AWS will report an error if you sent it exactly as shown.)

Here is an easier example you might try. It needs valid credentials.csv, but takes no parameters, and should work to list the buckets for the AWS account:
```
export AWS_DEFAULT_REGION=us-east-1
awsFillAndSign <credentials.csv --read-key aws-s3-list-buckets.curl | curl --config-file - --cacert cacert.pem
```

<aside>(You should have a cacert.pem, but if you want to test, and don't care about MITM risks see the CURL notice you get and consult the CURL documentation.)</aside>

## Learn more:
* Details on providing credentials
* Details on percent-encoding
* Customizing templates
* Customizing the set of built-in templates
* Troubleshooting

