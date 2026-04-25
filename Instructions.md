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




