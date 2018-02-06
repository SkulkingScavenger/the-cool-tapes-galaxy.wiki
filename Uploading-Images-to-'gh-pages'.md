you will need **git**, a **github account** and **editing rights**. If you have those, proceed. If not, you can...<br> 
 * download git for free <a href="https://git-scm.com/downloads">here</a><br>
 * create a free account <a href="https://github.com/join?source=header-home">here</a><br>
 * send me your correctly spelled **github username** at SkulkingScavenger@gmail.com or on discord<br>

NOTE: The following instructions use terminal commands. If you're using a GUI client, use its method instead of the terminal command for each step. All you should need to change is the `content` folder on the `gh-pages` branch

<b>If you have not already cloned the repository:</b><br>
1. Open up terminal (or git bash if you chose to install it) and navigate to the directory you want to keep the project in.<br>
2. clone the repository<br>
`git clone https://github.com/SkulkingScavenger/the-cool-tapes-galaxy.git`<br>
3. checkout the `gh-pages` branch<br>
`git checkout gh-pages`<br>
4. add your pictures to the `content` folder. There should be a bunch of .pngs there already<br>
5. Finally, push your changes to the cloud<br>
`git add .` (don't forget the period and exact spacing. its git shorthand for 'all')<br>
`git commit -m "a short description of what you changed"`<br>
`git push`<br>

<b>If you already have the repository cloned:</b><br>
1. pull down the latest version to avoid conflicts<br>
`git pull`<br>
2. checkout the `gh-pages` branch<br>
`git checkout gh-pages`<br>
3. add your pictures to the `content` folder as above<br>
4. push your changes<br>
`git add .`<br>
`git commit -m "your commit message here"`<br>
`git push`<br>

once github has finished processing (may take a few minutes) your picture will be available at<br>
`https://skulkingscavenger.github.io/the-cool-tapes-galaxy/content/whatever-you-named-your-picture.png`

<a herf="https://github.com/SkulkingScavenger/the-cool-tapes-galaxy/wiki/Guides">Back to Guides Home</a>