* <b>merge</b> your master code to release branch ex: ec-3.5

* <b>modify version</b> number in <b>install.rdf</b>

* <b>commit</b> the change <b>push</b> it to release branch ex:ec-3.5

* <b>create a tag with gpg sign</b> by using.
````javascript
         git tag -m"comments" -s"tag version"
         example: git tag -m"signed tag" -s "v3.5.0"
````

* <b>push tags</b> to GitHub repository using git push --tags.

* <b>draft new release</b>, go to  https://github.com/Ericsson/exchangecalendar/releases 
  select the (signed)tag already pushed by you to GitHub repository 
         ex: v3.5.0 

* release new version
        1. <b>build .xpi</b> file 
        2. run

               
````javascript
                             ./build.sh -u (preferred fr GitHub)
                                  or
                             ./build.sh -d (for Debian users with no update from GitHub).
````
        3. next <b>Create SHA1SUM</b>

````javascript
         openssl dgst -sha1 exchangecalendar-v3.5.0.xpi
````


        4. finally <b>upload sha1 output file</b> exchangecalendar-v3.5.0.xpi in release draft,
          prefer including release notes, then <b>publish</b>.. 

its done..
