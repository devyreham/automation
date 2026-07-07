Running
===
Installation
```
ansible-playbook -i [someinventory.yml] artemismq.yml --tags=install
```

Configuration
```
ansible-playbook -i [someinventory.yml] artemismq.yml --tags=configure
```

Installation of Queue message system
===

https://activemq.apache.org/components/artemis/documentation/

Download link:

https://dlcdn.apache.org/activemq/activemq-artemis/$VERSION//apache-artemis-$VERSION-bin.tar.gz

Networking
==
configuring the web server
https://activemq.apache.org/components/artemis/documentation/latest/web-server.html

configuring for reverse proxy in broke.xml
--
```
   <web path="web" customizer="org.eclipse.jetty.server.ForwardedRequestCustomizer">
           <binding name="artemis" uri="http://$SERVERIP:8161/artemismq">
                   <app name="branding" url="artemismq/activemq-branding" war="activemq-branding.war"/>
                   <app name="plugin" url="artemismq/artemis-plugin" war="artemis-plugin.war"/>
                   <app name="console" url="artemismq/console" war="console.war"/>
       </binding>
   </web>
```

Useful port numbers
--
web console 8161
all prototocol ports 61616/tcp
amqp 5672/tcp
stomp 61613/tcp
mqtt 1883/tcp
