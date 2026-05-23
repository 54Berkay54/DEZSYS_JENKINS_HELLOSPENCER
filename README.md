# Middleware Engineering "CI/CD Pipelines in Jenkins"
Verfasser: **Berkay Genc**

Klasse: **4CHIT**
## 1. Einführung
Im Rahmen dieser Laborübung wurde die Funktionsweise und der Einsatz von Continuous Integration und Continuous Deployment (CI/CD) als zentrales DevOps-Werkzeug untersucht. Als CI/CD-Plattform wurde Jenkins verwendet.
## 2. Ziel
Das Ziel der Übung war es, eine automatisierte Pipeline für eine bestehende Python Flask API ("Hello Spencer") aufzubauen. Die Pipeline soll den gesamten Software-Lebenszyklus von der Quellcode-Beschaffung (Source), über das Bauen (Build) und Testen (Test) bis hin zum lokalen Betrieb (Deployment) vollautomatisch abbilden.
## 3. Arbeitsschritte
### 3.1 Installation und Inbetriebnahme von Jenkins
Im ersten Schritt wurde Jenkins als Docker-Container implementiert.
``` dockerfile
version: '3.8'
services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins-service
    privileged: true
    user: root
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped

volumes:
  jenkins_home:
```
### 3.2 Jenkins-Initialisierung und Plugin-Konfiguration
Nach dem erfolgreichen Start des Containers wurde das initiale Administrator-Passwort direkt über das Terminal ausgelesen, um die Weboberfläche freizuschalten:
``` bash
docker exec jenkins-service cat /var/jenkins_home/secrets/initialAdminPassword
```
Anschließend erfolgten die Ersteinrichtung und die Plugin-Installation über das Web-Interface (`localhost:8080`):
+ **Freischaltung:** Eingabe des ausgelesenen Passworts.
+ **Basis-Ausstattung:** Auswahl der Option „Install suggested plugins“, um die Standard-Plugins automatisch zu installieren.
+ **Benutzerverwaltung:** Einrichten des ersten Admin-Benutzers.
+ **Erweiterung:** Über Manage Jenkins $\rightarrow$ Plugins wurde nachträglich das Plugin „Docker Pipeline“ installiert.
### 3.3 Konfiguration der CI/CD-Pipeline
Im Jenkins-Dashboard wurde ein neues Pipeline-Projekt mit dem Namen Spencer-Project angelegt und direkt an das entsprechende GitHub-Repository angebunden. Die Konfiguration wurde dabei wie folgt vorgenommen:
+ **Projekt-Typ:** Neues Element $\rightarrow$ Pipeline.
+ **Pipeline-Definition:** Um die Pipeline-Logik versioniert zu verwalten, wurde als Definition „Pipeline script from SCM“ gewählt.
+ **SCM (Source Code Management):** Git.
+ **Repository-URL:** `https://github.com/54Berkay54/DEZSYS_JENKINS_HELLOSPENCER`
+ **Branch-Spezifikator:** */main
### 3.4 Optimierung des Jenkinsfile
Um das Pipeline-Setup schlank zu halten und Komplexitäten durch zusätzliche Container („Docker-in-Docker“) zu vermeiden, wurde das Jenkinsfile so konfiguriert, dass es die Ressourcen des Jenkins-Hosts direkt nutzt (`agent any`).
Die Pipeline umfasst zwei wesentliche Phasen:
+ **Build-Stage:** Installation der benötigten Python-Abhängigkeiten (`flask`, `requests`, `pytest`) sowie die Initialisierung und Rechtevergabe für die API-Datendatei (`count.txt`).
+ **Test-Stage:** Automatische Durchführung der Unit-Tests mittels `pytest`.
``` jenkins
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh '''
                    # Installation der Python-Abhängigkeiten
                    python3 -m pip install flask requests pytest --break-system-packages
                    
                    # Initialisierung der Daten-Datei für die API
                    echo "0" > count.txt
                    chmod 666 count.txt
                '''
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m pytest tests/test_hello.py -v'
            }
        }
    }
}
```
## Quellen
+ https://elearning.tgm.ac.at/pluginfile.php/251839/mod_resource/content/5/introduction_cicd.pdf
+ https://semaphore.io/blog/cicd-pipeline
+ https://www.jenkins.io/doc/pipeline/tour/hello-world/#examples