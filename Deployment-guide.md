Bookmark URLs:
-
- CI Web Client: http://jbossews-trungdq88.rhcloud.com/
- CI Web Service: http://jbossews-trungdq88.rhcloud.com/API/getMovies?city=
- MongoDB GUI: https://jbossews-trungdq88.rhcloud.com/rockmongo/
- Openshift repository (require ssh authen): `ssh://54cb1bebfcf93359b800017d@jbossews-trungdq88.rhcloud.com/~/git/jbossews.git/`


MongoDB
-
**Connection:**
Use this configuration to connect to MongoDB in CI:

        String host = System.getenv("OPENSHIFT_MONGODB_DB_HOST");
        String sport = System.getenv("OPENSHIFT_MONGODB_DB_PORT");

**Authentication:**
- Root User:     admin
- Root Password: (check message)
- Database Name: jbossews

**Management GUI:**
- URL: https://jbossews-trungdq88.rhcloud.com/rockmongo/
- RockMongo User: admin
- RockMongo Password:(check message)

Deploy:
-
1. From Openshift git repository, pull code changes

     `git pull github master`

2. Merge conflicts if there is any

3. Push code to CI

     `git push openshift master`

4. Check the console message to see if the build is success

Crawl new data:
-
Connect SSH to the server

    rhc ssh jbossews

Move to deployed directory

    cd /var/lib/openshift/54cb1bebfcf93359b800017d/app-root/runtime/repo/crawler-app/target/

Start the crawler

    java -jar crawler-app-1.0-jar-with-dependencies.jar galaxy cgv bhd

That's it.