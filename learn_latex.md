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
    3. \underline{context} 下划线
    4. 单独换行符生成空格、两个换行符生成新段落
    5. \part{part} 部分
    6. \chapter{chapter} 章节
    7. \section{chapter} 一级章节名
    8. \subsection{chapter} 二级章节名
    9. \subsubsection{chapter} 三级章节名
    10. \includegraphics{head} 加入图片，head是图片名，需要先导入宏包
        1.  \includegraphics[width=0.5\textwidth]{head} 加入参数，调整图片大小0.5倍文本宽度
        2.  \begin{figure}
        3.  \centering  图片居中
        4.  \includegraphics{head}
        5.  \caption{标题}
        6.  \end{figure}
    11. begin、end 在begin、end之间共享环境
        1.  begin{环境}
        2.  end{环境}
    12. 列表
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
    13. 数学公式 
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
    14. 表格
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
# 数学公式
    1. a \times b a*b
    2. \frac{a}{b}  a/b
    3. + - = 一样
    4. a^{b} a的b次方
    5. x_1 下标 多个字符需要{}包起来
    6. \sqrt{} 开方
    7. \label{eq:name} 公式打标签
    8. \ref{eq:name} 引用标签
# 希腊字母
    1. \alpha
    2. \beta
    3. \gamma
