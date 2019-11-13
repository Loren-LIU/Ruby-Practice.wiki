* 3.1 命令行输入数据
* 3.2 文件的读取
* 3.3 方法的定义
* 3.4 其他文件的引用
> 本章介绍 Ruby 从命令行读取并处理数据的方法。另外，作为第 1 部分的总结，让我们来实际体验一下如何用 Ruby 实现 Unix 的 grep 命令，以便大家了解用 Ruby 编写程序的大概流程。

### 命令行输入数据
> 向程序传递数据，最简单的方法是使用命令行
> Ruby程序中，使用`ARVG` 这个**Ruby 预定义好的数组**来获取**从命令行传递过来的数据**。数组 `ARGV`中的元素，就是**在命令行中指定的**脚本字符串参数。

总结来看，从命令行输入数据，就是在执行一般操作`ruby 文件名`来运行代码时，如果我们在代码中使用了数组`ARVG`，那么我们就要给数组`ARVG`赋值，具体操作就是`ruby Ruby代码文件名称 参数值`  
> 从参数里得到的数据都是字符串，因此如果希望进行运算时，需要对获得的数据进行类型转换。把字符串转换为整数，我们可以使用 to_i 方法。
### 文件的读取
**3.2.3 从文件中读取指定模式的内容并输出**
> Unix 中有一个叫 grep 的命令。grep 命令利用正则表达式搜索文本数据，输出按照指定模式匹配到的行。我们试试用 Ruby 实现 grep 命令

```Ruby
pattern = Regexp.new(ARGV[0])
filename = ARGV[1]
file = File.open(filename)
# text = file.read
file.each_line do |line|
	if pattern =~ line
		# print "line", "\n"
		print line
	end
end
file.close
```
### 其他文件的引用
> 被其他程序引用的程序，我们称为**库（Library）**

* Ruby 使用`require`方法来引用库  
* 库名可以省略后缀 `.rb`

