
**GIT BASH / Linux bash**

 one liner  to download the original sample pack
(Not working in MAC)

```
for i in `wget -O - https://storage.googleapis.com/factory_content_sample_pools/ | grep -oP '\<Key\>.*?\</Key>'  | sed -e 's/<[^<>]*>//g' ` ; do echo --- $i ---;  wget https://storage.googleapis.com/factory_content_sample_pools/$i ; done 
```
In the  context of emergency content restoration - it still a problem to determine a mother folder for these packs, but there is at least  unreleased_manifest.xml with a list of sample packs that should go to ArtiphonExt2.


**Mac version**

Mac version of the one-liner to Download all Factory Samples. It should work for a standard Mac setup (although I haven't tested because I have downloaded GNU tools)


```
for i in `curl https://storage.googleapis.com/factory_content_sample_pools/ | grep -oE '<Key>.*?</Key>' | sed -e 's/<[^<>]*>//g' ` ; do echo --- $i ---; curl https://storage.googleapis.com/factory_content_sample_pools/$i -o $i; done
```


**Windows Powershell version**


Create an empty folder, then hold <SHIFT> and Right-Click the folder and choose "Open PowerShell Window here". When PowerShell opens paste in the one-liner and hit <ENTER>

![image](https://user-images.githubusercontent.com/12759924/214650594-2f5a45e8-3430-4383-a18d-03553f4958f7.png)


```
foreach($zip in ([xml](wget https://storage.googleapis.com/factory_content_sample_pools/).Content).ListBucketResult.Contents.Key){Write-Host "Downloading"$zip; (New-Object net.webclient).Downloadfile("https://storage.googleapis.com/factory_content_sample_pools/"+$zip, $pwd.Path+"\"+$zip);}
```

![image](https://user-images.githubusercontent.com/12759924/214650622-dff7141d-0b97-4eff-a9ff-87535eb72590.png)
