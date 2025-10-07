
# build
docker build -t pyspark-jupyter .

## run
`docker run -p 8888:8888 -p 4040:4040 -v $(pwd)/notebooks:/home/jovyan/work pyspark-jupyter`

spark ui -  available on `http://localhost:4040/`  after spark session gets created.  `-p 4040:4040 ` expose the ui running on docker to our local. 