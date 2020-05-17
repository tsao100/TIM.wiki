C:\Users\Jack\source>xsd
Microsoft (R) XML 結構描述/資料型別支援公用程式
[Microsoft (R) .NET Framework, Version 4.6.1055.0]
Copyright (C) Microsoft Corporation. All rights reserved.

xsd.exe -
    從指定來源產生結構描述或類別檔案的公用程式。

xsd.exe <schema>.xsd /classes|dataset [/e:] [/l:] [/n:] [/o:] [/s] [/uri:]
xsd.exe <assembly>.dll|.exe [/outputdir:] [/type: [...]]
xsd.exe <instance>.xml [/outputdir:]
xsd.exe <schema>.xdr [/outputdir:]

     - 選項 -

/classes
    產生此結構描述的類別。簡短形式為 /c。

/dataset
    產生此結構描述的子類別 DataSet。簡短形式為 /d。

/enableLinqDataSet
    為提供的結構描述產生已啟用 LINQ 的子類別化資料集。簡短形式為 '/eld'。

/element:<element>
    結構描述中所要處理的元素。簡短形式為 /e:。

/fields
    產生欄位，而不是屬性。簡短形式為 /f。

/order
    在所有物件成員上產生明確的順序識別項。

/enableDataBinding
    在所有產生的型別上實作 INotifyPropertyChanged 介面，
    以啟用資料繫結。簡短形式為 '/edb'。

/language:<language>
    用來產生程式碼的語言。請選擇 CS、VB、JS、VJS 或 CPP
    語言，或提供實作
    System.CodeDom.Compiler.CodeDomProvider 類別的完整檔案名稱。
    預設會使用 CS (CSharp) 語言。
    簡短形式為 /l:。

/namespace:<namespace>
    用來產生類別檔案的命名空間。預設的命名空間為全域命名空間。簡短形式為
    /n:。

/nologo
    隱藏橫幅。

/out:<directoryName>
    用來放置建立檔案的輸出目錄。預設為
    目前的目錄。簡短形式為 /o:。

/type:<type>
    組件中需要產生結構描述的型別。您可以提供多種型別。如果沒有提供
    型別，則會針對組件中所有的型別建立結構描述。
    簡短形式為 /t:。

/uri:<uri>
    結構描述中所要處理元素的 URI。簡短形式為 /u:。

     - 進階 -

/parameters:<file>
    從指定的 xml 檔案讀取命令列選項。簡短形式為 /p:。

     - 引數 -
<schema>.xsd       含有要匯入元素的結構描述名稱。
<assembly>.dll|exe 要針對其所含型別產生結構描述的組件名稱。
<instance>.xml     要從其推斷 xsd 結構描述的 xml 檔案名稱。
<schema>.xdr       要轉換成 xsd 的 xdr 結構描述名稱。
可以提供多個相同型別的檔案引數。
