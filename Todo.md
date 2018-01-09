# Profile
Bekannte aquieren (interessante Berufe) 
Über Projekt aufklären
"Daten spenden"



# Contact S. Kasberger wegen Rest API
_Done.  Läuft erstmal wieder._
ToDo: Perspektivisch eigener Server.

# Fix Android App Errors (Adrian)
**content:// statt file:// (myreader) API 27**
E/AndroidRuntime: FATAL EXCEPTION: main
                  Process: de.henning_net.android.funkzellenortung, PID: 14644
                  java.lang.IllegalStateException: Could not execute method for android:onClick
                      at android.support.v7.app.AppCompatViewInflater$DeclaredOnClickListener.onClick(AppCompatViewInflater.java:293)
                      at android.view.View.performClick(View.java:6294)
                      at android.view.View$PerformClick.run(View.java:24770)
                      at android.os.Handler.handleCallback(Handler.java:790)
                      at android.os.Handler.dispatchMessage(Handler.java:99)
                      at android.os.Looper.loop(Looper.java:164)
                      at android.app.ActivityThread.main(ActivityThread.java:6494)
                      at java.lang.reflect.Method.invoke(Native Method)
                      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438)
                      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:807)
                   Caused by: java.lang.reflect.InvocationTargetException
                      at java.lang.reflect.Method.invoke(Native Method)
                      at android.support.v7.app.AppCompatViewInflater$DeclaredOnClickListener.onClick(AppCompatViewInflater.java:288)
                      at android.view.View.performClick(View.java:6294) 
                      at android.view.View$PerformClick.run(View.java:24770) 
                      at android.os.Handler.handleCallback(Handler.java:790) 
                      at android.os.Handler.dispatchMessage(Handler.java:99) 
                      at android.os.Looper.loop(Looper.java:164) 
                      at android.app.ActivityThread.main(ActivityThread.java:6494) 
                      at java.lang.reflect.Method.invoke(Native Method) 
                      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438) 
                      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:807) 
                   Caused by: android.os.FileUriExposedException: file:///storage/emulated/0/Funkzellenortung/Verbindungen_b7145.csv exposed beyond app through Intent.getData()
                      at android.os.StrictMode.onFileUriExposed(StrictMode.java:1960)
                      at android.net.Uri.checkFileUriExposed(Uri.java:2348)
                      at android.content.Intent.prepareToLeaveProcess(Intent.java:9881)
                      at android.content.Intent.prepareToLeaveProcess(Intent.java:9856)
                      at android.content.Intent.prepareToLeaveProcess(Intent.java:9835)
                      at android.app.Instrumentation.execStartActivity(Instrumentation.java:1610)
                      at android.app.Activity.startActivityForResult(Activity.java:4487)
                      at android.support.v4.app.BaseFragmentActivityApi16.startActivityForResult(BaseFragmentActivityApi16.java:54)
                      at android.support.v4.app.FragmentActivity.startActivityForResult(FragmentActivity.java:67)
                      at android.app.Activity.startActivityForResult(Activity.java:4445)
                      at android.support.v4.app.FragmentActivity.startActivityForResult(FragmentActivity.java:732)
                      at android.app.Activity.startActivity(Activity.java:4806)
                      at android.app.Activity.startActivity(Activity.java:4774)
                      at de.henning_net.android.funkzellenortung.MyCSVReader.openFile(MyCSVReader.java:68)
                      at de.henning_net.android.funkzellenortung.Home.onDataClick(Home.java:188)
                      at java.lang.reflect.Method.invoke(Native Method) 
                      at android.support.v7.app.AppCompatViewInflater$DeclaredOnClickListener.onClick(AppCompatViewInflater.java:288) 
                      at android.view.View.performClick(View.java:6294) 
                      at android.view.View$PerformClick.run(View.java:24770) 
                      at android.os.Handler.handleCallback(Handler.java:790) 
                      at android.os.Handler.dispatchMessage(Handler.java:99) 
                      at android.os.Looper.loop(Looper.java:164) 
                      at android.app.ActivityThread.main(ActivityThread.java:6494) 
                      at java.lang.reflect.Method.invoke(Native Method) 
                      at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438) 
                      at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:807) 

**getAllCellInfo returns 99% Null bei API 27 **-> stackoverflow

**write storage permission **-> getExternalFilesDir(String) and getExternalCacheDir(). 
read storage permission überflüssig
_Done._

**Counter ungenau**

**CSVWriter/Reader Deprecated**