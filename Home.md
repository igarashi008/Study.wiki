# Jupyter Notebook

1. chrome使う

    [Jupyter Notebook設定方法](https://karupoimou.hatenablog.com/entry/2019/04/29/055658)
 ```
 #------------------------------------------------------------------------------
 # 変更箇所
 #------------------------------------------------------------------------------
 import webbrowser
 webbrowser.register('chrome', None, 
             webbrowser.GenericBrowser('C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe'))
 c.NotebookApp.browser = 'chrome'
 c.NotebookApp.open_browser = True
 #   - 2 opens a new tab,
 #   - 1 opens a new window,
 #   - 0 opens in an existing window.
 c.NotebookApp.webbrowser_open_new = 2
 #   最初に開くフォルダの指定,
 c.NotebookApp.notebook_dir = 'C:/work/python'
 ```

2. [並行処理・並列処理](https://qiita.com/ogihara/items/1b7f002b7d14a2710bce)
3. [Jupyter notebook never finishes processing using multiprocessing](https://stackoverflow.com/questions/47313732/jupyter-notebook-never-finishes-processing-using-multiprocessing-python-3)
4. 環境設定

    [Python, pipでrequirements.txt](https://note.nkmk.me/python-pip-install-requirements/)
```
$ pip freeze > requirements.txt
$ pip install -r requirements.txt --user
$ pip install oandapyV20
$ pip install schedule
$ pip install mplfinance
$ pip install mpl_finance
$ pip install nest_asyncio
$ pip install pyminizip
#エラーの場合、https://visualstudio.microsoft.com/downloads/でインストールを実施
```
5. [RuntimeError: This event loop is already running.]の対策

    [nest-asyncio - PyPI](https://pypi.org/project/nest-asyncio/)
# Matplotlib
1. [Matplotlib色](https://matplotlib.org/3.1.0/tutorials/colors/colormaps.html)
```
cmaps['Perceptually Uniform Sequential'] = [
            'viridis', 'plasma', 'inferno', 'magma', 'cividis']

cmaps['Sequential'] = [
            'Greys', 'Purples', 'Blues', 'Greens', 'Oranges', 'Reds',
            'YlOrBr', 'YlOrRd', 'OrRd', 'PuRd', 'RdPu', 'BuPu',
            'GnBu', 'PuBu', 'YlGnBu', 'PuBuGn', 'BuGn', 'YlGn']
```
# Git
1. [WindowsでCygwinを使ってcronする](http://hitorisu.hatenablog.jp/entry/2012/08/10/183612)

    [cron設定](https://eng-entrance.com/linux-command-crontab)

    管理者として実行Cygwin
```
$ cygrunsrv -I cron -p /usr/sbin/cron -a -n
$ cygrunsrv --start cron
$ crontab -e
#2時間おき
0 */2 * * * cd /cygdrive/c/work/GitHub/Test02; git add -A; git commit -m "Hourly backup"; git push https://igarashi008:Kshen123@github.com/igarashi008/Test02.git;
$ crontab -l
$ /usr/bin/cronevents
```
2. ローカルフォルダアクセス
```
$ cd /cygdrive/c/work
```
3. Git設定
```
$  git config --global user.email "you@example.com"
$  git config --global user.name "Your Name"
```
4. [Gitの基本](https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E5%9F%BA%E6%9C%AC-%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E5%B1%A5%E6%AD%B4%E3%81%AE%E9%96%B2%E8%A6%A7)

    git log --pretty=format:"%h - %an, %ar : %s"
# Cygwin
1. [Cygwin FAQ](https://cygwin.com/faq/faq.html#faq.using.fixing-fork-failures)
2. [cygrunsrv](https://ooo.iiyudana.net/htm/cygwin_chp15frame.htm)
# sklearn
1. [svm](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVR.html)

    kernel{‘linear’, ‘poly’, ‘rbf’, ‘sigmoid’, ‘precomputed’}, default=’rbf’

# Xcode
1. ソースコード開く

ViewControlSwift -> option + lClick 