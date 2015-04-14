<h2>git学习笔记</h2>

<p><a href="http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000" title="Git教程-廖雪峰">Git教程-廖雪峰</a></p>

<h3>概念</h3>

<figure><img src="DraggedImage.png" title="git结构图"/></figure>

<ul>
	<li><p>git管理的是文件的修改。</p>

		<p>工作区的文件修改后，add到stage(暂存区)，commit后提交到master</p></li>
	<li>git reset 命令挪动head指针到指定的版本</li>
</ul>

<h3>基础命令</h3>

<ul>
	<li>git add file <strong>-m参数，add所有修改的文件.</strong></li>
	<li>git commit -m “text&quot;</li>
	<li>git commit -a -m “all commit” &nbsp; <strong>一次性执行add和commit
		</strong></li>
	<li>git diff <strong>最新版本和当前工作区对比
		</strong></li>
	<li>git diff HEAD^^ HEAD^ -- file</li>
	<li>git diff version1 version2 — file</li>
	<li>git rm <strong>删除文件(恢复文件git checkout —file)</strong></li>
</ul>

<h3>回退命令：</h3>

<blockquote>
<p>没有git add</p>
</blockquote>

<ul>
	<li>git checkout &nbsp;-- file</li>
	<li><p>git checkout -- file </p>

		<p><strong>命令中的--很重要，没有--，就变成了“创建一个新分支”的命令，我们在后面的分支管理中会再次遇到git checkout命令。
		</strong></p></li>
</ul>

<blockquote>
<p>已经git add</p>
</blockquote>

<ul>
	<li>git reset HEAD file&nbsp;</li>
</ul>

<blockquote>
<p>已经git commit</p>
</blockquote>

<ul>
	<li>git reset --hard HEAD^ file</li>
	<li><p>git reset&nbsp;--hard&nbsp;版本号 file</p>

		<p>版本号可以通过<em>git reflog </em>或<em>git log</em>查看</p></li>
</ul>

<h3>github相关命令</h3>

<p>在仓库下执行相关命令</p>

<p>先在github上建立一个repository</p>

<ul>
	<li>git remote add origin https://github.com/apeipo/learngit.git </li>
	<li><p>git push -u origin master</p>

		<p>由于远程库是空的，我们第一次推送master分支时，加上了<strong>-u</strong>参数，Git不但会把本地的master分支内容推送的远程新的master分支，还会把本地的master分支和远程的master分支关联起来，在以后的推送或者拉取时就可以简化命令。</p></li>
	<li>git clone git@github.com:apeipo/gitskills.git <strong>从远程克隆</strong></li>
</ul>
