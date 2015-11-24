The MessageBundleTask can write a Groovy Enum as an alternative to a Java Interface:

Set option writeInterface to 'groovy-enum':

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

This could generate the enum:

     import de.viaboxx.nls.Msg

     /**
     * contains keys of resource bundle vtouch/bundles/dhl/Global/Global.
     * THIS FILE HAS BEEN GENERATED AUTOMATICALLY - DO NOT ALTER!
     */
     enum GlobalMsg implements Msg {
       /** {de} {en}  | en = Cancel */
        BtnCancel('BtnCancel'),
       /** {de} {en}  | en = Log off */
        BtnLogoff('BtnLogoff'),

       private GlobalMsg(String code) {
         this.code = code
       }

       static String getBUNDLE_NAME() {
         return "vtouch/bundles/dhl/Global/Global"
       }
     }

You need a runtime dependency to nlstools groovy Trait 'Msg' to use the enum.
The enums are useful if the app has multiple message bundles, split into separate MessageSources (org.springframework.context.MessageSource). Each enum contains the 'code' in the bundle and the bundleName.

Example (snippet):

    Map<String, MessageSource> sources 

    String getMessage(Msg msg, Object[] args, Locale locale) {
        MessageSource source = sources[msg.bundleName]
        if (source == null) throw new NoSuchMessageException(msg.bundleAndCode, locale)
        return source.getMessage(msg.code, args, locale)
    }