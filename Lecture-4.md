# Overview and Resources
Welcome back to our last session of F5CA Python 002. Today we're going to focus on wrapping learning about core Python up with some resources I'll present to you to take your knowledge of Python to the next level. We'll then dive into a few Python packages / modules I think you'll find useful. Finally, we'll take the application we started working on last week and "Dockerize" it; namely get it ready for release/distribution to interested parties.

# Resources
* (Intermediate / Advanced) Fluent Python: http://shop.oreilly.com/product/0636920032519.do 
* (Intermediate / Advanced) Effective Python: https://www.amazon.com/Effective-Python-Specific-Software-Development/dp/0134034287
* (Beginner) Learning Python: http://shop.oreilly.com/product/0636920028154.do
* (Beginner) Python Playground: https://nostarch.com/pythonplayground
* (Beginner) The Docker Book: https://www.dockerbook.com/
* (Beginner) Online docker practice: https://www.katacoda.com/courses/docker

Bottom line, take a few days, go heads down with one of the books above, and "know enough to be dangerous" :-) Practice; type out the examples in the books, even if they are easy. Trust me, it (two days of solid practice) will be worth your time!

# pip, requests, PyGreSQL, and os
* "pip is a package management system used to install and manage software packages written in Python. Many packages can be found in the Python Package Index"
    * https://pypi.python.org/pypi
    * pip is installed by default with Python 3 distributions
* Here is our lesson: [https://katacoda.com/chriszacny/scenarios/f5ca-python002-lesson4-modules](https://katacoda.com/chriszacny/scenarios/f5ca-python002-lesson4-modules)

# Python Release Engineering with Docker
Remember the application from last week? Let's build it into a Docker image and deploy it onto our internal Docker registry.
```
Get a copy of this repo onto your machine: 
mkdir f5ca002
git clone https://github.com/chriszacny/f5capy002.git .
cd BIGIPMemoryExporter
touch Dockerfile

Dockerfile contents:
FROM python:alpine
LABEL maintainer="zacny"
COPY memory_1_31_18 /
COPY memory_file_parser.py /
ENTRYPOINT ["python", "memory_file_parser.py"]

Build the image: 
docker build -t quay.pdsea.f5net.com/zacny/testmem .

Run it:
docker run quay.pdsea.f5net.com/zacny/testmem

Distribute it:
docker login quay.pdsea.f5net.com
docker push quay.pdsea.f5net.com/zacny/testmem

```
