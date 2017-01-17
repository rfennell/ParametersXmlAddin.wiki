# Using Parameters XML Addin for Visual Studio

When you using MSdeploy you should create a parameters.xml file that exposes your web.config settings at the time of installation. This enables good deployment habits, making it easier to set system specific values using deployment tools. The problem is that this file is a pain to write, it is series of XML blocks that contain XPath to find the entries to replace, typo’s are easy to introduce. 

If you install this VSIX package and you right click on a web.config file you will see an option to generate a parameters.xml file, click it, if the file does not exist it will be generated and added to the project. Entries will be made for all appSettings and any custom applicationSettings blocks replacing the values with __TAGS__ to be set via Release Management or your tool of choice.

So the web.config file

    <configuration>
        <applicationSettings>
            <Service.Properties.Settings>
                 <setting name="Directory1" serializeAs="String">
                 <value>C:\ABC1111</value>
            </setting>
            <setting name="Directory2" serializeAs="String">
                 <value>C:\abc2222</value>
            </setting>
          </Service.Properties.Settings>
       </applicationSettings>
       <appSettings>
           <add key="APPSETTING1" value="123" />
           <add key="AppSetting2" value="456" />
        </appSettings>
     </configuration>

generates the parameters.xml

    <parameters>
       <parameter name="APPSETTING1" description="Description for APPSETTING1" defaultvalue="__APPSETTING1__" tags="">
          <parameterentry kind="XmlFile" scope="\\web.config$" match="/configuration/appSettings/add[@key='APPSETTING1']/@value" />
       </parameter>
       <parameter name="AppSetting2" description="Description for AppSetting2" defaultvalue="__APPSETTING2__" tags="">
           <parameterentry kind="XmlFile" scope="\\web.config$" match="/configuration/appSettings/add[@key='AppSetting2']/@value" />
       </parameter>
       <parameter name="Directory1" description="Description for Directory1" defaultvalue="__DIRECTORY1__" tags="">
           <parameterentry kind="XmlFile" scope="\\web.config$" match="/configuration/applicationSettings/Service.Properties.Settings/setting[@name='Directory1']/value/text()" />  
        </parameter>
        <parameter name="Directory2" description="Description for Directory2" defaultvalue="__DIRECTORY2__" tags="">
            <parameterentry kind="XmlFile" scope="\\web.config$" match="/configuration/applicationSettings/Service.Properties.Settings/setting[@name='Directory2']/value/text()" />  
        </parameter>
  </parameters>  


If a parameters.xml file already exists then you are prompted first if you wish to replace it, if you don’t then you  are prompted if you wish to add any new entries in the web.config, or do nothing.

All the work is done via an XSL Transform, so if you need to transform extra settings just add to the embedded XSLT resource and rebuild the VSIX package.

So the tool won’t do everything, but should get you close to the file you need.