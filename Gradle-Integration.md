How to use the nlstools tasks in a build.gradle script.
The script includes generateBundles task in the build lifecycle.
The script offers additional tasks: bundlesExportExcel, bundlesImportExcel 

    def generatedI18nSources = 'generated/i18n/src/main'
    configurations {
      nlstools
    }
 
    dependencies {
        nlstools ["de.viaboxx:nlstools:2.6.2",
                 'org.apache.poi:poi:3.13']
    }

    task generateBundles {

        inputs.dir file('i18n/messages.xml')
        outputs.dir file("generated/i18n")

        doLast {
            ant.taskdef(name: 'msgbundle',
                    classname: 'de.viaboxx.nlstools.tasks.MessageBundleTask',
                    classpath: configurations.nlstools.asPath)

            ant.msgbundle(merged: "false",
                    bundles: 'i18n/messages.xml',
                    writeProperties: 'true',
                    writeInterface: 'groovy-enum',
                    exampleLocale: 'en',
                    writeSql: true,
                    sqlScriptDir: "generated/i18n/sql",
                    sqlDialect: "Postgres",
                    sourcePath: "$generatedI18nSources/groovy",
                    propertyPath: "$generatedI18nSources/resources")
        }
    }

    task bundlesExportExcel {
        doLast {
            ant.taskdef(name: 'convertBundles',
                    classname: 'de.viaboxx.nlstools.tasks.ConvertBundlesTask',
                    classpath: configurations.nlstools.asPath)

            ant.convertBundles(from: "i18n/messages.xml", to: "i18n/messages.xls")
        }
    }

    task bundlesImportExcel {
        doLast {
            ant.taskdef(name: 'convertBundles',
                    classname: 'de.viaboxx.nlstools.tasks.ConvertBundlesTask',
                    classpath: configurations.nlstools.asPath)
            ant.convertBundles(from: "i18n/messages.xls", to: "i18n/messages.xml")
        }
    }

    sourceSets {
        main {
            java {
                srcDir "$generatedI18nSources/java"
            }
            groovy {
                srcDir "$generatedI18nSources/groovy"
            }
            resources.srcDirs += "$generatedI18nSources/resources"
        }
    }

    compileJava.dependsOn generateBundles