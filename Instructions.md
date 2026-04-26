# Instructions that create new Layer

* ***FROM :*** Always create the first layer.
* ***RUN :*** every run commands creates a new layer.
* ***COPY***
* ***ADD***  

```
# Each of these creates a NEW layer

FROM ubuntu:20.04
RUN apt-get update
COPY ./app /app
ADD https://example.com/file.tar.gz /app
```

---

# Instructions that does not create new Layer but create metadata

* ***CMD :*** It specifies the command that runs when your container starts. It is like the main program for your container. You can easily override it at runtime.
```
# 1. Create the Dockerfile

FROM openjdk:11
COPY Main.java .
RUN javac Main.java      <- # Default command to run the compiled class
CMD ["java", "Main"]

# 2. Build the Image
docker build -t java-cmd-demo .

# 3. Run Normally (Default Behavior). This executes: java Main
docker run java-cmd-demo
# Output: Hello from Java CMD!

# 4. Override CMD at Runtime. This replaces "java Main" entirely with "ls", which just lists files

docker run java-cmd-demo ls

# Output: Dockerfile Main.class Main.java
```
```
# 1. Create a Dockerfile with multiple CMDs

FROM openjdk:11
CMD ["echo", "First CMD"]       <- # First CMD (Ignored)
CMD ["echo", "Second CMD"]      <- # Second CMD (Ignored)
CMD ["echo", "Final CMD Wins"]  <- # Last CMD (The Winner)

# 2. Build the image
docker build -t cmd-test .

# 3. Run the container
docker run cmd-test                   <- # o/p   Final CMD Wins

# 4. Override CMD at Runtime.          <- # override will change the last cmd file 
docker run cmd-test ls
```

**In CMD instruction, You specify the type of program (the executable) and its main entry point or arguments.**

**Breaking down the type and Main program**
The _CMD_ array is simply the command you would type in a terminal, split into pieces.
  * _Case 1 :_ CMD with 1 argument
  `This is used when the command is simple and the main program is the executable itself, needing no additional flag.[text](url)`









* ***ENTRYPOINT :*** It specifies the command that runs when your container starts. It is like the main program for your container. You can not override it at runtime. When you add a value at the end of docker run, Docker does not delete the ENTRYPOINT. Instead, it appends (adds) your input to the end of the existing command.

```
# Step 1: Create the Dockerfile

FROM ubuntu:20.04
ENTRYPOINT ["echo", "Hello from ENTRYPOINT"]

# Step 2: Build the Image
docker build -t ep-demo .

# Step 3: Run Normally
docker run ep-demo                  <- # Executes: echo "Hello from ENTRYPOINT"

# Output: Hello from ENTRYPOINT

# Step 4: Try to Override (APPENDS)
docker run ep-demo "New Value"             <- # Executes: echo "Hello from ENTRYPOINT" "New Value"

# Output: Hello from ENTRYPOINT New Value

# Step 5: Proof of Appending
docker run ep-demo ls                <- # Even if you try to run 'ls', it just echoes the word 'ls'

# Output: Hello from ENTRYPOINT ls
```
```
ENTRYPOINT + CMD gives you flexibility too
With both defined, you can override the CMD arguments:

FROM ubuntu
ENTRYPOINT ["echo"]
CMD ["Hello World"]
```

* ***ENV :*** It sets environment variables inside your Docker contaainer. These variables can be used by your application or scripts running inside the container. These variables can store things like db connections details, API keys or any other setting your application needs to know.
```
FROM ubuntu:20.04

ENV DB_HOST=localhost
ENV DB_USER=root
ENV DB_PASS=secret

CMD ["sh", "-c", "echo Connecting to $DB_HOST with user $DB_USER"]
```

* ***ARG :*** It is short for arguments. It is used to define variables that you can pass in while building your docker image. Think of them like temporary settings that only exists during the building process. Imagine you are building a web application image and you want to let people choose the port it runs on. You could use **ARG** to define a port variable and then use that variable in your **EXPOSE** command. You dont have to use **ARG** with **EXPOSE** , **ARG** is helpfull when you want to make your dockerfile more flexible. For example, you can let users specify the port when they build the image. If you always want to use the same port, you caan just put it directly in the **Expose** command.

```
# Step 1: Create Dockerfile
FROM ubuntu:20.04
ARG PORT=8080         <- # Define build-time argument
RUN echo "Building app on port \$PORT"            <- # Use ARG during build
CMD ["sh", "-c", "echo App will run on port \$PORT"]

# Step 2: Build image (default ARG value)
docker build -t arg-demo .

# Step 3: Build image with custom ARG
docker build -t arg-demo --build-arg PORT=9090 .

# Step 4: Run container
docker run arg-demo
```

* ***EXPOSE :*** It tells docker which port your container will use to communicate with outside world.

```
# Step 1: Create Dockerfile
FROM nginx:latest
EXPOSE 80

# Step 2: Build the Image
docker build -t expose-demo .

# Step 3: Run WITHOUT port mapping (will NOT be accessible from browser)
docker run expose-demo

# Step 4: Run WITH port mapping (required to access)
docker run -p 8080:80 expose-demo

# Now open in browser:
# http://localhost:8080
```

* ***WORKDIR :*** It sets the working directory for any **RUN**,**CMD**,**ENTRYPOINT**,**COPY** and **ADD** instructions that follow it in your dockerfile. It is like changing the default folder for those commands.

  * Without WORKDIR → commands run in root (/)
  * With WORKDIR → commands run inside specified folder
  * WORKDIR = default folder for all next commands

```
# Step 1: Create Dockerfile

FROM ubuntu:20.04
WORKDIR /app
RUN touch file.txt        <- # This will be created inside /app
COPY . .                  <- # Files copied into /app
CMD ["sh", "-c", "pwd && ls"]

# Step 2: Build the Image
docker build -t workdir-demo .

# Step 3: Run the container
docker run workdir-demo

# Output:
# /app
# file.txt
```

***You will create individual images for each service and docker compose helps them to talk to each other by creates a network for your service, so they can easily find and communicate with each other. It also manages the order in which they start up, so everything works smoothly.***

***MetaData is like adding labels or notes to your images. It doesnot affect how the cintainer run, but it helps your organize and find images more easily. It is not used when the container is running , it is more for informational purpose.***







