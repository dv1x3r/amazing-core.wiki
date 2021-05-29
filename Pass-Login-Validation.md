ClientManager.cs

```cs
OnCreateSession()
=> GSFLoginSvc.GSFRequest(
    GameSettings.username, GameSettings.password, sitePin, mLanguageID, userQueueingToken, GetEnvironmentData(), token, mAuthenticationType, GameSettings.cnl + GameSettings.clickid)
=> LoginResponseHandler() => StartLogin() => GetTiers() => GSFGetTiersSvc.GSFRequest() => GetTiersResponseHandler() => GetSiteFrame()
=> GSFGetSiteFrameSvc.GSFRequest(1, null, null, null, null, null, false)
=> GetSiteFrameResponseHandler()
    if assetMap != null // fill SiteContentFactory.Instance.mSiteContents["SiteFrameContent"] with SiteContent.mSiteContent dictionary (string, GSFAsset)
    => SiteContentFactory.Instance.CreateContent("SiteFrameContent", assetMap) => CreateContent() => siteContent.LoadContent(assetMap, null) => SiteContentFactory.Instance.AddAsset("SiteFrameContent", Asset)
=> AnimationLoaded()
    NixManager.Instance.animationAssets = assetMap["Nix_Animation_Unity3D"]
    DownloadManager.LoadAsset("AudioMapping.txt", mappingLoadedCallback, typeof(TreeNode))
    DownloadManager.LoadAsset("UI/Layouts/Chat_NPC_Layout.txt", null, typeof(TreeNode))
    ClientManager.audioClipList = assetMap["Audio"]
    ClientManager.preloadList = assetMap["Preload_PrefabUnity3D"]
    ClientManager.configList = assetMap["Config_Text"]
    ClientManager.movieList = assetMap["Movie_Unity3D"]
        if assetMap["LocalizedText"] != null
        => AssetDownloadManager.LoadAssetMap({"LocalizedText": assetMap["LocalizedText"]}, LoadPreloadedAssets);
        => ?
=> LoadPreloadedAssets()
=> LoadPreloadAssetsCommand.Begin()
=> AssetDownloadManager.LoadAssetMap({"Preload_PrefabUnity3D": assetMap["Preload_PrefabUnity3D"]}, PreloadFinished, true);
=> ?
=> PreloadFinished()
    if GameObject.Find("ShadersList") == null
    => DownloadManager.LoadAsset("ShadersList.unity3d", -1L, OnShadersLoaded, typeof(AssetBundle), null, true, false, false, new GSFOID(4, 0, 1, 42L), OnShadersLoadedError);
    => ?
=> PreloadComplete()


Player_Base should be with Animation component (AvatarAssembler.mAnimObject);

```

Player_Base.unity3d preload prefab =>
DownloadManager.LoadAsset(item10, adc.HandlePreloadPrefabUnity3D, typeof(GameObject), null, true, false, null);  
return LoadAsset(asset.fullUrl, asset.fileSize, callback, type, param, isPersistent, skipFileCache, false, null, errorCallback);

* Best Unity Asset Bundles tutorial ever: https://www.youtube.com/watch?v=GTe1Aepl0p4
* mainAsset object is required, so we must use deprecated BuildAssetBundle method: https://docs.unity3d.com/ScriptReference/BuildPipeline.BuildAssetBundle.html
* BuildAssetBundle example #1: https://gist.github.com/yaeda/5410868
* BuildAssetBundle example #2: http://what-when-how.com/Tutorial/topic-2672jtdb7f/Mastering-Unity-Scripting-361.html