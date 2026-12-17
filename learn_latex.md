# 结构
    所有命令以\开头
    \documentclass{article} 指定文档类型article、report、book、beamer（幻灯片）等
        · 中英文混搭 \documentclass[UTF8]{ctexart}
    · beagin前面的都是前言，可以指定文档格式、页面尺寸、宏包
    \title{}
    \author{}
    \date{\today}

    宏包
    \usepackage{graphicx}

    \begin{document}

    \maketitle 在当前位置生成标题
    正文
    \end{document}

# 基础命令
    1. \textbf{context} bf: bold font 黑体
    2. \textit{context} it: italic 斜体
    3. abstract 摘要
    4. \underline{context} 下划线
    5. 单独换行符生成空格、两个换行符生成新段落
    6. \part{part} 部分
    7. \chapter{chapter} 章节
    8. \section{chapter} 一级章节名
    9. \subsection{chapter} 二级章节名
    10. \subsubsection{chapter} 三级章节名
    11. \includegraphics{head} 加入图片，head是图片名，需要先导入宏包
        1.  \includegraphics[width=0.5\textwidth]{head} 加入参数，调整图片大小0.5倍文本宽度
        2.  \begin{figure}
        3.  \centering  图片居中
        4.  \includegraphics{head}
        5.  \caption{标题}
        6.  \end{figure}
    12. begin、end 在begin、end之间共享环境
        1.  begin{环境}
        2.  end{环境}
    13. 列表
        1.  有序列表
            1.  begin{itemize}
            2.  \item 列表元素1
            3.  \item 列表元素2
            4.  end{itemize}
        2.  无序列表
            1.  begin{enumerate}
            2.  \item 元素
            3.  \item 元素
            4.  end{enumerate}
    14. 数学公式 
        1.  $行内公式$ 
        2.  单独成行
            1.  /begin{equation}
            2.  公式
            3.  /end{equation}
        3.  单独成行简写
            1.  \[
            2.  公式
            3.  \]
        4. 公式指令 https://www.novamath.org/zh-cn/latex.html
        5. \over 几分之几
        6. {} 表达式
    15. 表格
        1.  \begin{table}
        2.  \centering 居中
        3.  caption{标题}
        4.  \begin{tabular}{|l|c|r|p{2cm}|} 表示有3列，第一列左对齐，第二列居中，第三列右对齐;竖线边框;p列宽
        5.  \hline
        6.  单元格1 & 单元格2 & 单元格3 & 单元格4\\
        7.  \hline
        8.  单元格1 & 单元格2 & 单元格3 & 单元格4\\
        9.  \hline
        10. 单元格1 & 单元格2 & 单元格3 & 单元格4
        11. \hline
        12. \end{tabular}
        13. \end{table}
    16. 图片
        1.  \usepackage{graphicx}
        2.  \begin{figure}
        3.  \centering
        4.  \includegraphics[width=0.6/textwidth]{image.png}
        5.  \caption{name}
        6.  \end{figure}
    17. 参考文献 环境thebibliography
        1. \begin{thebibliography}[1]
        2.     \bibitem{zhangsan2024}
        3.     张三. \textit{LaTeX 入门}. 北京：科学出版社，2024.
        4. \end{thebibliography}
        5. 引用 \cite{zhangsan20240}
    18. \footnote{note} 脚注
    19. \tableofcontents 目录
    20. \newpage 另起一页
# 数学公式
    1. a \times b a*b
    2. \frac{a}{b}  a/b
    3. + - = 一样
    4. a^{b} a的b次方
    5. x_1 下标 多个字符需要{}包起来
    6. \sqrt{} 开方
    7. \label{eq:name} 公式、标题打标签
    8. \ref{eq:name} 引用标签
    9. 多个公式一起写：align环境  &给后面对齐， \\换行
       1.  usepackage{amsmath}
       2.  begin{align}
       3.  a+b&=1 \\
       4.  x+y&=2 \\
       5.  end{align}
# 希腊字母
    1. \alpha
    2. \beta
    3. \gamma


# 其他符号
    1. ^\circ\mathrm{C} 摄氏度

# 页面格式
    1.  页边距
        1.  \usepackage[top=2.5cm,bottom=2.5cm,left=2.5cm,right=2.5cm]{geometry}  or
        2.  \usepackage[margin=2.5cm]{geometry}   页边距
    2.  行间距
        1.  \usepackage{setspace}
        2.  \onehalfspacing 1.5倍行距
        3.  \doublespacing 2倍行距
        4.  \begin{spacing}{2}
        5.  这里是 2 倍行距的内容。
        6.  \end{spacing}
    3.  首行缩进
        1.  \setlength{\parindent}{2em}
    4.  段落间距
        1.  \parskip
        2.  \setlength{\parskip}{0.5em}
    5.  页码样式
        1.  \pagenumber{roman} 摘要目录
        2.  \pagenumber{arabic} 正文