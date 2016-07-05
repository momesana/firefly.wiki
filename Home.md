After the installation your Hybris System should be set up for automatic DB updates. 
The next step to automate your deployment is the usage of migration scripts. With firefly you can use scripts in native SQL, BeanShell, ImpEx and Groovy format.

# Overview
Scripts that Firefly should execute during the migration process are called “change”. 
All your changes are stored in a folder called “changes”. This folder needs to be located at the root of your extension.
To manage your changes, Firefly uses a XML based data format. You can link the XSD in your favourite IDE using the URL: https://raw.githubusercontent.com/neuland/firefly/master/resources/schema/firefly-v1.xsd
Every XML file located in the change folder needs to be compliant with this schema. 

# Organise your changes 
There are two ways to organise your changes. You can either use change list files or use changes directly. What you want to use, will differ from extension to extension. If you have many changes and many committers you will probably use change list files. Otherwise the direct usage of changes will be sufficient.

Example:
```
    changes/0.1_createJob.xml
    changes/0.2_addPaymentMethod.xml
    changes/0.3_cleanCustomerData.xml
```

## Direct change files
All files found in the change directory will be executed by in alphabetically order. 

Example:
```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <changeDescription xmlns="http://firefly.neuland-bfi.de/v1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://firefly.neuland-bfi.de/v1 https://raw.githubusercontent.com/neuland/firefly/master/resources/schema/firefly-v1.xsd">
        … List of changes …
    </changeDescription>
```

## Change list files
As with direct change files, all files found in the change directory will be executed by in alphabetically order. But in a change list file you can link other change files in any order you like. 
This can be very helpful if you want to define the order of execution during a merge in your VCS.

Example:
 ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <changeList xmlns="http://firefly.neuland-bfi.de/v1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://firefly.neuland-bfi.de/v1 https://raw.githubusercontent.com/neuland/firefly/master/resources/schema/firefly-v1.xsd">
        <change file="unitTest/noOp.xml"/>
        <change file="unitTest/anotherNoOp.xml"/>
   </changeList>
```

# Meta information for your changes
You can add as many changes to a change file as you need. Within a change file, every change must be identified uniquely using the author and id attributes.
Every script can be added to the change as content of the XML or can be linked and store in a different file.

Example:
 ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <changeDescription xmlns="http://firefly.neuland-bfi.de/v1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://firefly.neuland-bfi.de/v1 https://raw.githubusercontent.com/neuland/firefly/master/resources/schema/firefly-v1.xsd">
        <beanShell author="jUnit" id="1">
            print(ctx.getBeanDefinitionNames().length);
        </beanShell>
        <groovy author="jUnit" id="2"><![CDATA[
            println ctx.beanDefinitionNames.size()
        ]]></groovy>
        <sql author="jUnit" id="3">
            SELECT COUNT(p_name) AS EXTENSION_COUNT FROM FireflyExtension;
        </sql>
        <sql author="jUnit" id="4">
            UPDATE FireflyExtension SET p_name = p_name;
        </sql>
        <impEx author="jUnit" id="5"><![CDATA[
            INSERT_UPDATE FireflyExtension;name[unique=true]
            ;firefly
        ]]></impEx> 
        <groovy author="jUnit" id="6" file="scripts/beans.groovy" /> 
    </changeDescription>
```

# Run your changes
If you choose not to run Firefly automatically, you can start it via ant. Use the ```firefly-update``` target to start the ugrade. To see the upcoming changes to your database use the ant ```firefly-simulate``` target.

During development to you may want to start the changes without using ant or restarting the server. For this, you can use the hAC groovy console. 
```
   ctx.getBean('fireflyService').migrate()
   println 'done'
```
```
   println ctx.getBean('fireflyService').simulate()
```

## Running Groovy-Changes
If you use the ```println``` command in a groovy change, the result will be added to you log file automatically while the script is running. This is usefull if you have some changes that take a while and want to follow the progress.

## Running SQL-Changes
Every change is commited automatically. So you should not use a ```commit``` within a change. 

Also keep in mind, that most DB systems (like oracle) perform a auto commit after a DDL (Data Definition Language) command. So you chould create seperate changes for those type of commands. This way, Firefly can resume the update even if one command fails.