# Jupyter Notebook
[Jupyter Notebook設定方法](https://karupoimou.hatenablog.com/entry/2019/04/29/055658)
### chrome使う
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
# Matplotlib
[Matplotlib色](https://matplotlib.org/3.1.0/tutorials/colors/colormaps.html)
```
cmaps['Perceptually Uniform Sequential'] = [
            'viridis', 'plasma', 'inferno', 'magma', 'cividis']

cmaps['Sequential'] = [
            'Greys', 'Purples', 'Blues', 'Greens', 'Oranges', 'Reds',
            'YlOrBr', 'YlOrRd', 'OrRd', 'PuRd', 'RdPu', 'BuPu',
            'GnBu', 'PuBu', 'YlGnBu', 'PuBuGn', 'BuGn', 'YlGn']
```