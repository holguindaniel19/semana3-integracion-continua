// Pipeline como codigo: Checkout -> Validar -> Build -> Test, con bloque post.
// Es el mismo flujo que corren GitHub Actions (.github/workflows) y CircleCI (.circleci).
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)                       // el Checkout se hace en su propia etapa
        timeout(time: 15, unit: 'MINUTES')
        timestamps()                                    // hora en cada linea del log (plugin timestamper)
        disableConcurrentBuilds()                       // dos builds a la vez chocarian (mismos nombres de contenedor)
        buildDiscarder(logRotator(numToKeepStr: '15'))  // guarda solo los ultimos 15 builds
    }

    triggers {
        githubPush()               // disparo inmediato si GitHub puede llegar a Jenkins (webhook)
        pollSCM('H/2 * * * *')     // respaldo: revisa GitHub cada ~2 minutos (Jenkins local, sin IP publica)
    }

    environment {
        COMPOSE_PROJECT_NAME = 'ci-productos'   // evita mezclar los contenedores de CI con los locales
        POSTGRES_DB          = 'productos_db'
        API_PORT             = '8090'
        // Jenkins comparte el Docker del equipo: nombres distintos a los del stack local (api-app, database)
        API_CONTAINER_NAME   = 'ci-api-app'
        DB_CONTAINER_NAME    = 'ci-database'
        // Una sola vez: crea POSTGRES_CREDS_USR y POSTGRES_CREDS_PSW (enmascaradas en el log)
        POSTGRES_CREDS       = credentials('postgres-credentials')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Descargando el codigo desde GitHub...'
                checkout scm
                sh 'git log -1 --format="Commit %h - %an - %s"'
            }
        }

        stage('Validar') {
            steps {
                echo 'Revisando que docker-compose.yml y los scripts sean validos...'
                conCredenciales('''
                    docker version
                    docker compose version
                    docker compose config -q
                    bash -n tests/test-comunicacion.sh
                ''')
            }
        }

        stage('Build') {
            steps {
                echo 'Construyendo las imagenes de los dos servicios...'
                conCredenciales('''
                    docker compose build --pull api-app
                    docker compose pull database
                    docker image ls
                ''')
            }
        }

        stage('Test') {
            steps {
                echo 'Levantando el compose y probando la comunicacion API <-> PostgreSQL...'
                conCredenciales('''
                    set -o pipefail
                    bash tests/test-comunicacion.sh 2>&1 | tee resultado-pruebas.log
                ''')
            }
        }
    }

    post {
        failure {
            echo 'BUILD FALLIDO: logs de los contenedores para diagnosticar.'
            conCredenciales('docker compose logs --no-color || true')
        }
        always {
            archiveArtifacts artifacts: 'resultado-pruebas.log', allowEmptyArchive: true
            echo 'Limpiando contenedores y volumen de prueba...'
            conCredenciales('docker compose down -v --remove-orphans || true')
        }
        success {
            echo 'BUILD CORRECTO: las imagenes se construyeron y los contenedores se comunican.'
        }
    }
}

// Ejecuta un script de shell con las variables que espera docker-compose.yml.
// Se usan comillas simples: Groovy no interpola la contrasena (la expande el shell).
def conCredenciales(String script) {
    sh '''#!/bin/bash
        set -e
        export POSTGRES_USER="$POSTGRES_CREDS_USR"
        export POSTGRES_PASSWORD="$POSTGRES_CREDS_PSW"
    ''' + script
}
