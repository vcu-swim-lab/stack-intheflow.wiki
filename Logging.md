# Table of Contents

### <sup>[I. Introduction](#Introduction)</sup>

### <sup>[II. Client](#Client)</sup>
<sup>[1. Log4j2](#Log4j2)</sup>

<sup>[2. Logging Class](#Logging)</sup>

<sup>[3. LogServer Class](#LogServer)</sup>

### <sup>[III. Server](#server)</sup>
<sup>[1. Logstash](#Logstash)</sup>

<sup>[2. Elasticsearch](#Elasticsearch)</sup>

<sup>[3. Kibana](#Kibana)</sup>

***

# <a name="Introduction">Introduction</a>
In order to generate the best experience for its users, Stack in The Flow collects anonymized usage data that aids us in the ongoing development process. This goal is achieved through the use of powerful open source software that is able to generate, collect, aggregate, and produce visualizations for our data. The client side utilizes Apache's Log4j2 utility, an extensible logging framework. The server is a fully functional ELK stack, a set of log centralization applications provided by the Elastic company. These applications include Logstash, which is a data collection pipeline, Elasticsearch, a search engine base on Apache Lucene, and Kibana, a web based front end that interacts with Elasticsearch. Below you will find information on how these features are used in conjunction with SITF in greater detail, as well as reference materials to the applications in question. *Please note that code used in examples is subject to change*.

***

# <a name="Client">Client</a>

### <a name="Log4j2">Log4j2</a>
Apache's Log4j2 is a lightweight logging utility that abstracts away some of the more verbose statements that are often associated with collecting application log data<sup>[1](#note1)</sup>. When an application runs, Log4j2 checks the class path for an xml configuration file<sup>[2](#note2)</sup> (In our case, this file is located in /src/main/resources/log4j2.xml). This file describes the functionality of the logging statements being used. 

    <?xml version="1.0" encoding="UTF-8"?>
    <Configuration status="WARN" packages="log4j2.plugins">
        <Appenders>
            <RollingFile name="RollingFile"
                         fileName="${LOG_PATH:call}/logfile.log"
                         filePattern="${LOG_PATH:call}/logfile-%d{yyyy-MM-dd}-%i.log.gz">
                <Policies>
                    <SizeBasedTriggeringPolicy size="512 kB"/>
                </Policies>
                <DefaultRolloverStrategy max="1" />
            </RollingFile>
        </Appenders>
        <Loggers>
            <Logger name="ROLLING_FILE_APPENDER"
                    level="INFO" additivity="false">
                <AppenderRef ref="RollingFile" />
            </Logger>
            <Root level="TRACE">
                <AppenderRef ref="RollingFile"/>
            </Root>
        </Loggers>
    </Configuration>
*(SITF's Log4j2 configuration file)*

Here, you specify the different loggers, appenders, layouts, and policies that Log4j2 will use in the application. In our case, we use one logger that references a rolling file appender that will collect data in a file up to 512kb in size before rolling over to a new file. Our policy is to only keep one rollover file, so after that threshold has been reached, Log4j2 will delete the older file and create a new one. 

Log4j2 also supports plugins that will change the configuration file at runtime. The "packages" attribute specifies where these plugins are located. An example of calling a log4j2 plugin would be "${LOG_PATH:call}/logfile.log", which calls our LogPathLookup plugin.

    @Plugin(name = "LOG_PATH", category = StrLookup.CATEGORY)
    public class LogPathLookup implements StrLookup{

        @Override
        public String lookup(String key) {

            return PathManager.getLogPath();
        }

        @Override
        public String lookup(LogEvent event, String key) {
            return PathManager.getLogPath();
        }
    }
*(SITF's Log4j2 plugin)* 

this is a simple lookup<sup>[3](#note3)</sup> that uses intellij's openapi to grab the IDE specific path for storing logs of the operating system in use.

### <a name="Logging">Logging Class</a>

Due to project resources, we don't want too many people connecting to our pipeline at the same time, so to make efficient use of the server, we only send the logs once the user has crossed a specific threshold. To track this, we put another class in front of Log4j2. The Logging class handles both the generation of logging statements as well as checking the Log4j2 log file size and the resultant call to the LogServer once the threshold has been passed. When log statements need to be collected, the developer creates an instance of the Logging class rather than Log4j2 itself. 

    public void info(String info){

        File file = new File(PathManager.getLogPath() + "/logfile.log");
        System.out.println(file.length());
        if (file.length() > 500){
            LogServer logServer = new LogServer();
            logServer.LogToServer(file);
            file.delete();
        }

        String message = "{" + "\"" + "ProjectCode" + "\"" + ":" +"\"" + identifier + "\"" + ", " + info;

        try {
            Logger logger = LogManager.getLogger("ROLLING_FILE_APPENDER");
            logger.info(message);
        }
        catch (Exception e){
            e.printStackTrace();
        }
    }
(Logging's info method)

It's also important to note that the specific data format we are logging in is JSON. This works in conjunction with the data aggregations from the server. Logging's info method begins a JSON string by grabbing a hashed version of the project code. The string is then completed by the string being passed by the caller. 

    private Logging logger = new Logging();

    logger.info("\"" + "DifficultyEventType" + "\"" + ":" + "\"" + "NonEditRatioAutoQuery" + "\"" + ", " + "\"" + "scroll"
    + "\"'" + ":" + eventCounts.getOrDefault(EditorEventType.SCROLL, 0) + ", " +
                                                "\"" + "click" + "\"" + ":" + 
    eventCounts.getOrDefault(EditorEventType.CLICK, 0) + ", " +
                                                "\"" + "insert" + "\"" + ":" + 
    eventCounts.getOrDefault(EditorEventType.INSERT, 0) + ", " +
                                                "\"" + "delete" + "\"" + ":" + 
    eventCounts.getOrDefault(EditorEventType.DELETE, 0) + "}"
                                        );
(excerpt from DifficultyModel class)

Here, the logging class initiates the necessary constructions. Then we pass in the tail end of our JSON string. The escape literals allow us to put quotes inside of our string and maintain it as a proper JSON object. If logging in javascript, you would simply use single and double quotes, i.e. ' "hello":"world" '. 

### <a name="LogServer">LogServer Class</a>

Once the logging threshold has been passed. The Logging class sends the liable file to the LogServer class to get it ready for transport. The class grabs the JSON strings from the file and appends them to a valid JSON array through the use of string builder, whose string object is then sent over HTTP through the use of JAX-RS. This lets our ELK stack read each object in the array as its own separate "event" to be indexed into elasticsearch.

    public void LogToServer(File file){
        try{
            StringBuilder foo = new StringBuilder();
            Scanner scanner = new Scanner(file);
            foo = foo.append("{" + "\"" + getUUID() + "\"" + ": [");
            while(scanner.hasNextLine()){
                foo = foo.append(scanner.nextLine());
                if(scanner.hasNextLine()){
                    foo = foo.append(", ");
                }

            }
            foo = foo.append("]}");
            builder = target.request();
            response = builder.put(Entity.json(foo.toString()));
            response.close();
            scanner.close();

        }catch(Exception e){
            e.printStackTrace();
        }
    }
(LogServer's LogToServer method)

In order to identify the user sending the logs, we generate a random unique UUID.

    public String getUUID() {

        String uuid;
        PropertiesComponent c = PropertiesComponent.getInstance();
        uuid = c.getValue("uuid");

        if (uuid == null){
            String save = UUID.randomUUID().toString().replace("-", "");
            c.setValue("uuid", save);
            uuid = c.getValue("uuid");
        }

        return uuid;
    }
(LogServer's GetUUID method)

By leveraging intellij's PropertiesComponent service, we're able to save and retrieve the UUID generated for the user with just a few lines of code.

***

# <a name="Server">Server</a>

*Note that all of the software present on the server is registered as a service, so they will start on boot. If you need to restart a specific instance of the ELK stack, you can use standard systemctl commands*

### <a name="Logstash">Logstash</a>

Logstash is a data collection tool that revolves around creating pipelines to collect, transform, and send data coming to the server<sup>[4](#note4)</sup>. It supports a diverse set of plugins that allow for different kinds of I/O as well as filters to parse the data that it is ingesting. Opening up a new pipeline in Logstash involves the creation of a config file that specifies it's input, filter(if necessary), and output<sup>[5](#note5)</sup>.

    input {
            http {
                    host => ****
                    port => ****
                    user => ****
                    password => ****
                    codec => json
                    }
    }
    filter {
            json {
                    source => "message"
                 }

    }
    output {
            elasticsearch {
                    hosts => [ "localhost:****" ]
            }

    }
(SITF's Logstash config. Information omitted for security reasons)

By default, these files are located in the /etc/logstash/conf.d directory. Our pipeline ingests JSON data over HTTP and then uses a JSON filter<sup>[6](#note6)</sup> to parse the data and index it into our Elasticsearch instance. *Logstash needs enough free system memory to create a pipeline. If you can't create a new pipeline, you may need to lower the JVM heap size of the elasticsearch instance, discussed in further detail below*.
 
### <a name="Elasticsearch">Elasticsearch</a>

Elasticsearch is a near real time search engine that stores its data in indexes, which are a collection of related documents<sup>[7](#note7)</sup>. Given that we are using Kibana to interface with Elasticsearch, the primary focus of this article will be prominent configuration settings related to our Elasticsearch index. 

Elasticsearch can be a bit unwieldy with memory if you aren't careful, but with intelligent use of aggregations and the curator plugin, you can manage Elasticsearch on low memory setups. The configuration file for Elasticsearch can be found at /etc/elasticsearch/elasticsearch.yml<sup>[8](#note8)</sup>. 

    # ---------------------------------- Network -----------------------------------
    #
    # Set the bind address to a specific IP (IPv4 or IPv6):
    #
    network.host: localhost
    #
    # Set a custom port for HTTP:
    #
    http.port: 9200
    #
    # For more information, consult the network module documentation.
(An except of SITF's Elasticsearch configuration).

The only thing to note here that is different from the default settings is that we are pointing Elasticsearch to localhost, as we are running the entire stack on the same server. JVM settings<sup>[9](#note9)</sup> can be found at /etc/elasticsearch/jvm.options

    ## JVM configuration

    ################################################################
    ## IMPORTANT: JVM heap size
    ################################################################
    ##
    ## You should always set the min and max JVM heap
    ## size to the same value. For example, to set
    ## the heap to 4 GB, set:
    ##
    ## -Xms4g
    ## -Xmx4g
    ##
    ## See https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html
    ## for more information
    ##
    ################################################################

    # Xms represents the initial size of total heap space
    # Xmx represents the maximum size of total heap space

    -Xms512m
    -Xmx512m
(SITF's JVM configuration for elasticsearch) 

If running multiple pipelines, it may be advisable to lower the JVM heapsize. 

Finally, the Elasticsearch curator plugin<sup>[10](#note10)</sup> is called on boot to delete indexes older than 30 days. The command for this is located in /etc/rc.d/rc.local, and the curator action file<sup>[11](#note11)</sup> that we use is located in /opt/elasticsearch-curator/swimrecycle.yml.

    ---
    # Remember, leave a key empty if there is no value.  None will be a string,
    # not a Python "NoneType"
    #
    # Also remember that all examples have 'disable_action' set to True.  If you
    # want to use this action as a template, be sure to set this to False after
    # copying it.
    actions:
      1:
        action: delete_indices
        description: >-
          Delete indices older than 30 days (based on index name), for logstash-
          prefixed indices. Ignore the error if the filter does not result in an
          actionable list of indices (ignore_empty_list) and exit cleanly.
        options:
          ignore_empty_list: True
          disable_action: False
        filters:
        - filtertype: pattern
          kind: prefix
          value: logstash-
        - filtertype: age
          source: name
          direction: older
          timestring: '%Y.%m.%d'
          unit: days
          unit_count: 30
(SITF's curator action file)

Changing the "unit_count:" field will change the age of the indexes to be deleted.

### <a name="Kibana">Kibana</a>

Kibana<sup>[12](#note12)</sup> is our interface to Elasticsearch. It runs through a web browser and lets you create data visualizations of your indexes. Most of the Kibana interactions are intuitive and can be configured through the UI (the only thing to note in /etc/kibana/kibana.yml is that Kibana points to our Elasticsearch instance running on localhost). As such, this article will be more focused on what we put in front of Kibana, namely a reverse proxy through Nginx<sup>[13](#note13)</sup>. Our Nginx configuration file can be found at /etc/nginx/conf.d/kibana.conf 

    server {
            listen 80;

            server_name example.com;

            auth_basic "Restricted Access";
            auth_basic_user_file /etc/nginx/htpasswd.users;

            location / {
                    proxy_pass http://localhost:5601;
                    proxy_http_version 1.1;
                    proxy_set_header Upgrade $http_upgrade;
                    proxy_set_header Connection 'upgrade';
                    proxy_set_header Host $host;
                    proxy_cache_bypass $http_upgrade;
            }
    }
(SITF's nginx configuration)

Nginx is configured to read from the conf.d directory and serve our Kibana instance to the public. Kibana access can be granted by the project lead.

***

**References**

<a name="note1">1</a>: [https://logging.apache.org/log4j/2.x/](https://logging.apache.org/log4j/2.x/) Apache Software Foundation. Retrieved 2017-08-06.

<a name="note2">2</a>: [https://logging.apache.org/log4j/2.x/manual/configuration.html](https://logging.apache.org/log4j/2.x/manual/configuration.html) Apache Software Foundation. Retrieved 2017-08-06.

<a name="note3">3</a>: [https://logging.apache.org/log4j/2.x/manual/lookups.html](https://logging.apache.org/log4j/2.x/manual/lookups.html) Apache Software Foundation. Retrieved 2017-08-06.

<a name="note4">4</a>: [https://www.elastic.co/guide/en/logstash/current/introduction.html](https://www.elastic.co/guide/en/logstash/current/introduction.html) elastic company. Retrieved 2017-08-07.

<a name="note5">5</a>: [https://www.elastic.co/guide/en/logstash/current/configuration.html](https://www.elastic.co/guide/en/logstash/current/configuration.html) elastic company. Retrieved 2017-08-07.

<a name="note6">6</a>: [https://www.elastic.co/guide/en/logstash/current/plugins-filters-json.html](https://www.elastic.co/guide/en/logstash/current/plugins-filters-json.html) elastic company. Retrieved 2017-08-07.

<a name="note7">7</a>: [https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) elastic company. Retrieved 2017-08-07.

<a name="note8">8</a>: [https://www.elastic.co/guide/en/elasticsearch/reference/current/settings.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/settings.html) elastic company. Retrieved 2017-08-07.

<a name="note9">9</a>: [https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html) elastic company. Retrieved 2017-08-07.

<a name="note10">10</a>: [https://www.elastic.co/guide/en/elasticsearch/client/curator/5.1/index.html](https://www.elastic.co/guide/en/elasticsearch/client/curator/5.1/index.html) elastic company. Retrieved 2017-08-07.

<a name="note11">11</a>: [https://www.elastic.co/guide/en/elasticsearch/client/curator/5.1/actionfile.html](https://www.elastic.co/guide/en/elasticsearch/client/curator/5.1/actionfile.html) elastic company. Retrieved 2017-08-07.

<a name="note12">12</a>: [https://www.elastic.co/guide/en/kibana/5.5/index.html](https://www.elastic.co/guide/en/kibana/5.5/index.html) elastic company. Retrieved 2017-08-07.

<a name="note13">13</a>: [https://nginx.org/en/docs/](https://nginx.org/en/docs/) elastic company. Retrieved 2017-08-07.