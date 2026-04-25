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

<img width="809" height="220" alt="image" src="https://github.com/user-attachments/assets/9c6f9c5e-7e7d-478e-b58c-d518d4baea2d" />




* ***ENTRYPOINT :*** It specifies the command that runs when your container starts. It is like the main program for your container. You can not override it at runtime.

<img width="809" height="220" alt="image" src="https://github.com/user-attachments/assets/1da8a864-e923-4157-8263-74aabbdc3dc0" />




