### 闪退
   闪退的错误基本上是“Fatal Signal 11(SIGSEGV)”,即内存引用错误，错误栈中会有类似这种的符号“#00 pc 00a3b342”，需要有带符号表的so才能看懂。
### 定位方法
   一般说来定位崩溃有两种方式，一是打包的时候勾选“Development Build”，这样通过adb logcat可以直接看到崩溃日志，另一种就是通过符号表 
 的方式来定位，这种方式更通用，Unity已将带有符号表的so公开，放在PlaybackEngines/androidplayer/variations/mono/release/symbols下，在androidsdk中找到arm-linux-androideabi-addrline命令，然后执行arm-linux-androideabi-addrline -f -C -e 
PlaybackEngines/androidplayer/variations/mono/release/symbols/armeabi-v7a/libunity.sym.so 00a3b342 就可以还原错误栈，另外如果是il2cpp，那么每次打包后都需要拿到生成的il2cpp的符号表so。生成的方法参考[生成IL2CPP符号表so](https://support.unity3d.com/hc/en-us/articles/115000177543-Where-I-can-get-the-symbols-file-for-the-libil2cpp-so-library-in-an-Android-IL2CPP-build-to-symbolicate-call-stacks-from-crashes-on-my-production-builds-)

     using UnityEngine;
     using System.Collections;
     using UnityEditor.Callbacks;
     using UnityEditor;
     using System.IO;
     using System;

    public class MyBuildPostprocessor  
    {
        [PostProcessBuildAttribute()]
        public static void OnPostprocessBuild(BuildTarget target, string pathToBuiltProject)
        {
                if (target == BuildTarget.Android)
                    PostProcessAndroidBuild(pathToBuiltProject);
        }

        public static void PostProcessAndroidBuild(string pathToBuiltProject)
        {
                UnityEditor.ScriptingImplementation backend = 
                UnityEditor.PlayerSettings.GetScriptingBackend(UnityEditor.BuildTargetGroup.Android) as 
                UnityEditor.ScriptingImplementation;

                if (backend == UnityEditor.ScriptingImplementation.IL2CPP)
                {
                        CopyAndroidIL2CPPSymbols(pathToBuiltProject, PlayerSettings.Android.targetDevice);
                }
        }

        public static void CopyAndroidIL2CPPSymbols(string pathToBuiltProject, AndroidTargetDevice targetDevice)
        {
                string buildName = Path.GetFileNameWithoutExtension(pathToBuiltProject);
                FileInfo fileInfo = new FileInfo(pathToBuiltProject);
                string symbolsDir = fileInfo.Directory.Name;
                symbolsDir = symbolsDir + "/"+buildName+"_IL2CPPSymbols";

                CreateDir(symbolsDir);

                switch (PlayerSettings.Android.targetDevice)
                {
                      case AndroidTargetDevice.FAT:
                        {
                            CopyARMSymbols(symbolsDir);
                            CopyX86Symbols(symbolsDir);
                            break;
                        }
                      case AndroidTargetDevice.ARMv7:
                        {
                            CopyARMSymbols(symbolsDir);
                            break;
                        }
                      case AndroidTargetDevice.x86:
                        {
                            CopyX86Symbols(symbolsDir);
                            break;
                        }
                      default:
                      break;
                }
        }


        const string libpath = "/../Temp/StagingArea/libs/";
        Const string libFilename = "libil2cpp.so.debug";
        private static void CopyARMSymbols(string symbolsDir)
        {
                string sourcefileARM = Application.dataPath + libpath + "armeabi-v7a/" + libFilename;
                CreateDir(symbolsDir + "/armeabi-v7a/");
                File.Copy(sourcefileARM, symbolsDir + "/armeabi-v7a/libil2cpp.so.debug");
        }

        private static void CopyX86Symbols(string symbolsDir)
        {
                string sourcefileX86 = Application.dataPath + libpath + "x86/libil2cpp.so.debug";
                File.Copy(sourcefileX86, symbolsDir + "/x86/libil2cpp.so.debug");
        }

        public static void CreateDir(string path)
        {
                if (Directory.Exists(path))
                    return;

                Directory.CreateDirectory(path);
        }
    }


参考文章：https://blog.uwa4d.com/archives/USparkle_Crash.html
