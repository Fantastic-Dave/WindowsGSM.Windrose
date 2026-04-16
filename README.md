# setup

download the zip from the repo from Code > Download zip

extract it into windowsgsm/plugins folder

either refresh plugins or restart windowsgsm

install the dedi then run the server let it fully start up then stop it

then edit the config file that is generated in R5/ServerDescription.json

you will see a line with "InviteCode" this is what you will use to join the server.
to set the server name find "ServerName" and type your server name after : "my awsome server", inside the quotes

example below

{
	"Version": 1,
	"DeploymentId": "0.10.0.1.6-02cb3254",
	"ServerDescription_Persistent":
	{
		"PersistentServerId": "1235684D16AD4157289A0D4013161623",
		"InviteCode": "feedbeef",
		"IsPasswordProtected": false,
		"Password": "",
		"ServerName": "my awesome server",
		"WorldIslandId": "70A5684D16AD4157289A0D4013161234",
		"MaxPlayerCount": 8,
		"P2pProxyAddress": "127.0.0.1"
	}
}
