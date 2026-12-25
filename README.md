# securitytxttestcases.com
https://securitytxttestcases.com

Hosts with test cases for the [spaze/security-txt](https://github.com/spaze/security-txt) smoke tests, one host per test case.

## Adding a test case

1. Add a server block with the exact name to `conf/nginx/prod-securitytxttestcases.com.conf`:
   ```
   server {
       server_name something.securitytxttestcases.com;
       include /srv/www/securitytxttestcases.com/conf/nginx/prod-server.conf;
   }
   ```
   Use a single label under `securitytxttestcases.com`, the wildcard certificate covers no more than that.
2. Put its files in `site/something.securitytxttestcases.com/`, or add locations to the block, or both.
   If the test case answers with a web page, the page needs a `<!-- test-case: something -->` comment in it, where `something` is the host's label, because the tests look for it. The visible text can change at any time, the comment can't.
3. List the host in `site/securitytxttestcases.com/index.html`.
4. Deploy, then test and reload nginx.

DNS and the certificate are wildcards and need no change.

Labels longer than 21 characters need `server_names_hash_bucket_size 128` in the `http` block. The setting is shared by all sites on the server and nginx allows it only once, so it belongs to the server's config, not to this repo.
