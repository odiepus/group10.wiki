<h1>Rules for branching and merging</h1>
<div>
<h2>DO NOT DELETE, RENAME OR MOVE ANY OF THE FILES</h2>
<ol>
<li>Whenever you pull the code, always create a new branch. This makes sure the master is always a working version</li>
<li>Whenever you want to merge your code, create a pull request and under the assignees tab on the right side, assign the other 2 group members and create the pull request at the bottom This will let everyone know your intentions and make communication easier and also so we can review each others code before breaking everything</li>
<li>When you are assigned a pull request you should review the code and approve or don't approve so that everyone is in agreeance</li>
<li>Whenever you merge with the master or any other branch, make sure you delete the old branch and keep your visual studio and github consistent</li>
<li>Commit as often as you want but after you create a pull request do not commit more until someone approves it</li>
<li>Only create branches off the master. Creating them off other branches will lead to some being too far ahead from other branches and the master</li>
</ol>
</div>
<h1>Troubleshooting Visual Studio + fixed issues</h1>
<div>
<h3>Add all of the problems you have resolved at the bottom of the list. Just create a new li element</h3>
<ol>
<li>Added a gitignore file because it was causing weird issues with committing. I think you may have had that issue too Hector with having to commit the folder instead of the files. The gitignore should fix it. If the problem persists then go to TeamExplorer>>Settings>>Repository Settings>> and it'll say ignore file and either say edit or Add and if its add then press add and I'll resolve it in a merge later</li>
<li>I tried updating the file structure so the folders are in the correct locations. Please give me feedback if everything is working fine for you guys</li>
<li>Since we are all using different versions of Visual Studio there is going to be a lot of retargeting. Never push a branch that does not build or run like you intended</li>
</ol>
</div>