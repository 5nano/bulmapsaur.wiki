scp -i id_rsa /home/matiaszeitune/mezeitune/proyecto-final/bulmapsaur.tar.xz  matizeitune@34.69.189.16:/home/matizeitune

y despues correr con nohup python script &

Para dejar corriendo el servidor de imagenes:
nohup python -m http.server 8080 &