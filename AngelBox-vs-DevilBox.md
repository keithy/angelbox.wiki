* D: The root path is defined ${DEVILBOX_PATH}
* A: Uses ${PWD} i.e. '.'
----
* D: Docker Images are specified by version only - cytopia/${MYSQL_SERVER}:latest
* A: Docker Images are specified by their complete identifier - ${MYSQL_SERVER}
    * e.g. MYSQL_SERVER=yobasystems/alpine-mariadb:armhf #supports arm
----
* D: MySQL/PG Data directory has version appended to it - ${HOST_PATH_MYSQL_DATADIR}/${MYSQL_SERVER}
* A: MySQL/PG Data directory is set by the user. - ${HOST_PATH_MYSQL_DATADIR}
----
