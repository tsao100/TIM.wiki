# 2020 April 18:

## Object Hierarchy
1. TrackCenterLine + Rail + ThirdRail + Fastener + TrackForm = Track
    * This Object Hierarchy needs to be tested, due to I am not so familiar with the real world and the abstract world.
1. Tracks + Civil + E&M = Railway
    * This would be the extreme target of this project.

## Research:
1. P2P
    * [6.1 Peer-to-Peer (P2P) System](https://sls.weco.net/node/12916)
    * [Peer to peer networking in C# using WebRTC](https://github.com/Phylliida/P2P.NET)
    * [Code a simple P2P blockchain in Go!](https://medium.com/@mycoralhealth/code-a-simple-p2p-blockchain-in-go-46662601f417)
    * [Blockchain-P2P-Network](https://github.com/Amine-Smahi/Blockchain-P2P-Network)

1. Blockchain

## Wish list:
***
1. Run in Revit 2018, 2019,.... **Work start on April, 21, 2020. Finished**
    * [Multi-Targeting Revit Versions, CAD Terms, Textures](https://thebuildingcoder.typepad.com/blog/2018/06/multi-targeting-revit-versions-cad-terms-texture-maps.html)

    * [How to maintain revit plug-ins for multiple versions](https://archi-lab.net/how-to-maintain-revit-plug-ins-for-multiple-versions/)
1. Localization and multi-lanaguage **Finished**
    * [Automatically localizing applications with Google Translate](https://www.codeproject.com/Articles/443592/Automatically-localizing-applications-with-Google)

    * [Localized applications for the Revit Exchange Store](https://adndevblog.typepad.com/aec/2013/08/localized-applications-for-the-revit-exchange-store.html)
1. The data XML to resident in the Revit storage. **Work start on August, 17, 2020.**
    * Work @ "ReadLandXML()"
    * ALD檔案的擴充性不佳，多年來的經驗得知xml格式是首選，未來配合LandXml的格式擴充，除了解決擴充性外，也可與商業軟體進行資料交換。
***
    * Create the Track Alignment data editor based on the Windows Form environment.<----------------August, 21, 2020.
        > Use DataGridView windows form control.

1. There is a bug to be debug: CX, CY while the circular curve length greater or equal than half circle.
1. GetTurnoutDCList()
1. Data driven system with DMU in Revit
1. Track Quantity Survey (TQS) to be listed in Revit or exported to Excel.
1. DMU in Revit
1. The element, ModelCurve, created in the revit document, can setEntity to store extra data. The work flow: create a data structure, attach it to a ModelCurve, populate it with data, and retrieve the data back from the ModelCurve. 也就是說線形資料可以透這個方法"附著在(attach to)" ModelCurve.
1. Check the distance, Chainage and the disatnce between Baseplates or other equipments.

