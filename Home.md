# Getting Started

1. Download or clone the PluginWizard repository.

    git clone https://github.com/electric-cloud/PluginWizard.git

2. Copy to a new directory, say 'MyPlugin'.

    cp -r PluginWizard MyPlugin

3. Assign a version number to your plugin, e.g., 1.0.0. Edit META-INF/plugin.xml (key, version, label) with the name and version of your plugin.

4. Setup the directory structure for your sample procedure 'Sample Procedure'.

    mkdir "MyPlugin/dsl/procedures/Sample Procedure"

Create a file named procedure.dsl with the following content:

    procedure 'Sample Procedure', {

        step 'Sample Step',
          command: new File(pluginDir, 'dsl/procedures/Sample Procedure/script.groovy').text,
          shell: 'ec-groovy'
    }

Create a file named form.xml with the following content:

    <editor>
        <formElement>
            <type>entry</type>
            <label>My Parameter:</label>
            <property>myParam</property>
            <required>1</required>
            <configuration>1</configuration>
            <documentation>Sample parameter.</documentation>
        </formElement>
    </editor>


Create another file named script.groovy with the following content:

    import com.electriccloud.client.groovy.ElectricFlow
    ElectricFlow ef = new ElectricFlow()

    def value = ef.getProperty(propertyName: 'myParam')?.property?.value
    println "Parameter Value: $value"


5. Finally, build the plugin using [https://github.com/electric-cloud/ecpluginbuilder](ecpluginbuilder)

    ecpluginbuilder

    Plugin version is 1.0.0
    Plugin name is PluginWizard
    Folders to pack: [META-INF dsl htdocs pages specs wiki]
    Going to folder: /Users/imago/Documents/ecloud/plugins/PluginWizard/META-INF
    Going to folder: /Users/imago/Documents/ecloud/plugins/PluginWizard/dsl
    Going to folder: /Users/imago/Documents/ecloud/plugins/PluginWizard/htdocs
    Going to folder: /Users/imago/Documents/ecloud/plugins/PluginWizard/pages
    Going to folder: /Users/imago/Documents/ecloud/plugins/PluginWizard/specs
    Going to folder: /Users/imago/Documents/ecloud/plugins/PluginWizard/wiki
    Packed dependencies: /Users/imago/Documents/ecloud/plugins/PluginWizard/build/lib-20190218151456.zip
    Dependency chunk size is 1048576
    Checksum is a4191cbbc5dcbd0fec4664b9c2eef238
    Build directory is /Users/imago/Documents/ecloud/plugins/PluginWizard/build
    Plugin XML path is /Users/imago/Documents/ecloud/plugins/PluginWizard/build/META-INF/plugin.xml
    Build archive: /Users/imago/Documents/ecloud/plugins/PluginWizard/build/PluginWizard-1.0.0.zip
    Build archive: /Users/imago/Documents/ecloud/plugins/PluginWizard/build/PluginWizard.zip
    Success!


6. Import the plugin zip file into your ElectricFlow server and promote it.

Your plugin procedure is now available for use!

# Samples

The plugins below were built with Plugin Wizard:

1. https://github.com/electric-cloud/EC-Docker
2. https://github.com/electric-cloud-community/EC-AWS-CloudFront
3. https://github.com/electric-cloud-community/EC-Github
4. https://github.com/electric-cloud-community/EC-Datical