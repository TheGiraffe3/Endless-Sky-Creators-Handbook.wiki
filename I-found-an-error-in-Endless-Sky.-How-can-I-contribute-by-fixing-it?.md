[Original text](https://docs.google.com/document/d/19dpxTR1yiF42Vl2hadVG8n89nwjjMtv9xADt7DFOlyw/edit#heading=h.md7gq5vjgq6m), by **bene_dictator**

<hr>

Endless Sky is built by its community; without it, there wouldn't be as much of the game as you play today. The beauty of an open-source game like Endless Sky is that anybody can submit direct changes to the game's data or codebase.

These submissions for change are called **pull requests (PRs)** and are made on **GitHub**, where the source code of Endless Sky is found. Opening a pull request for the first time may be daunting, but it is easier than it seems.
### Opening a Pull Request
1. Before you can open a pull request, you need to make a GitHub account. Sign up for GitHub and follow their instructions.
2. Once you have made a GitHub account, go to [Endless Sky's repository](https://github.com/endless-sky/endless-sky). **Create a fork** of the endless-sky repository by clicking on the "Fork" button on the top right and then clicking "Create a new fork". You can name the fork whatever you'd like, but you should probably leave it as endless-sky. Click the green "Create Fork" button once you're done.

<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/80760808-ddaa-43c9-85dc-ea31fc60e6ec" width=49%/>

3. In your new fork, click on the button that says "**master**". This button displays a menu that shows all of the branches in your fork. **Create a new branch** and name it "fix".

<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/4c2e990c-bc93-4505-8871-05ed43393ac2" width=49%/>

4. In your new branch, **find the file with the error(s)** in it. If it is to do with a mission, ship, or outfit, it will be under the data folder, which is split into different species. Once you've found the error, **click the button with the pen on it** to edit it. You may need to navigate back to the error if GitHub jumps you back up to the top of the file. (Note: if you noticed other errors, you can also put them into this PR.)

<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/5d62cda2-eed6-4fb6-8984-714b2b558bd9)" width=49%/>

5. **Make your edits** in the text field, then **save the edits with the 'Commit changes…' button**. Make sure the commit is to your new branch; don't open a pull request to your master branch.

<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/847ee17f-37f2-4561-a87f-5539dfaf4454" width=49%/>
<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/40185093-2815-4631-90a8-044847e5df04" width=49%/>

6. Once you've committed the edit, **go back to your branch's "code" tab** on the top navigation bar (next to issues, pull requests, etc.). There should be a new field with a button that says "Compare & Pull Request". **Click Compare & Pull Request** to open the pull request creation screen.

<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/bb0800d3-4bbb-41d7-928d-834f68e3b69f" width=49%/>

7. **Title the pull request** something like "fix: error in <name of text file you edited>". **Edit the description** to say that it closes this issue and that you've added that missing period. Then **click on "Create Pull Request"**.

<img src="https://github.com/DarcyManoel/Endless-Sky-Creators-Handbook/assets/32188044/0374f4d0-ecb5-4ede-8c4b-b8f783716a66" width=49%/>

After you've opened the pull request, other contributors will look at it and discuss merging it into the master branch of the endless-sky repository. Once it's merged by a developer, well done! You've become a contributor to Endless Sky!

If you have an idea to improve Endless Sky with a new mission or story, you can now do it yourself with a pull request. You can learn more about creating content on the [repository's wiki](https://github.com/endless-sky/endless-sky/wiki).
### Further information: what is GitHub?
GitHub is a platform that allows programmers to control changes to the code of projects, through repositories and pull requests to those repositories. It is based on Linus Torvalds' Git system, which is accessed through a command-line interface. The above process does the same thing without the command line.

Many well-known projects are developed on GitHub, so it is a good platform to get to know.

<sub>Created in November 2023 by bene_dictator</sub>