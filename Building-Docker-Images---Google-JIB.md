You can build your image with JIB (you don’t even need Docker running!) and ship it straight up to the docker registry by running the following:

Note: I am using my docker registry username in the image name so that it is uploaded correctly, you’ll want to swap out `juanpablo` for your own username.
```bash
./mvnw compile com.google.cloud.tools:jib-maven-plugin:1.2.0:build -Dimage=juanpablo/goal-ranges-and-bonuses:jib -DskipTests -Djib.to.auth.username=$USERNAME -Djib.to.auth.password=$PASSWORD
```
If you want JIB to build against your local docker install and not push the image to the registry you can run the following:
```bash
./mvnw compile com.google.cloud.tools:jib-maven-plugin:1.2.0:dockerBuild
```

Start the new container (you can watch the logs with `docker logs -f goal` if you want):
```bash
docker run -d --name goal -p 8080:8080 juanpablo/goal-ranges-and-bonuses:jib
```