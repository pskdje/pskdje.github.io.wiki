# page

## 可以分析出的信息

| 名称 | 推测 |
|------|------|
| path | 实际文件路径 |
| relative_path |  |
| excerpt |  |
| previous | 上一篇的页面对象 |
| id | 合成的基本路径 |
| collection |  |
| next | 下一篇的页面对象 |
| output |  |
| content | 页面内容 |
| url | 页面链接 |
| draft |  |
| categories |  |
| layout | 使用的页面样式 |
| title | 页面标题 |
| date | 日期时间 |
| slug |  |
| ext | 原始文件扩展名 |
| tags |  |

<details>
<summary>数据</summary>

**第一篇**

```json
{
	"path":"_posts/2024-12-02-test.md",
	"relative_path":"_posts/2024-12-02-test.md",
	"excerpt":"<h1 id=\"测试\">测试</h1>\n\n",
	"previous":{
		"path":"_posts/2024-12-01-create.md",
		"relative_path":"_posts/2024-12-01-create.md",
		"excerpt":"<h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n",
		"previous":null,
		"id":"/posts/2024/12/01/create",
		"collection":"posts",
		"next":{
			"path":"_posts/2024-12-02-test.md",
			"relative_path":"_posts/2024-12-02-test.md",
			"excerpt":"<h1 id=\"测试\">测试</h1>\n\n",
			"previous":{
				"path":"_posts/2024-12-01-create.md",
				"relative_path":"_posts/2024-12-01-create.md",
				"id":"/posts/2024/12/01/create",
				"collection":"posts",
				"url":"/posts/2024/12/01/create.html",
				"draft":false,
				"categories":[],
				"layout":"posts",
				"title":"create",
				"date":"2024-12-01 00:00:00 +0000",
				"slug":"create",
				"ext":".md",
				"tags":[]
			},
			"id":"/posts/2024/12/02/test",
			"collection":"posts",
			"next":null,
			"output":null,
			"content":"# 测试\n\n目前还没有去看~~（或者说没找到好的）~~教程，现在正在瞎摸索中。\n\n先试试看，总觉得在这样下去都要自己写了。\n",
			"url":"/posts/2024/12/02/test.html",
			"draft":false,
			"categories":[],
			"layout":"posts",
			"title":"test",
			"date":"2024-12-02 00:00:00 +0000",
			"slug":"test",
			"ext":".md",
			"tags":[]
		},
		"output":null,
		"content":"<h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n<p>text text text</p>\n\n<p><em>abcdef</em></p>\n\n<p><strong>abcdef</strong></p>\n\n<p><strong><em>abcdef</em></strong></p>\n\n<div class=\"language-plaintext highlighter-rouge\"><div class=\"highlight\"><pre class=\"highlight\"><code>&lt;p&gt;code&lt;p&gt;\n</code></pre></div></div>\n\n<p>文本</p>\n",
		"url":"/posts/2024/12/01/create.html",
		"draft":false,
		"categories":[],
		"layout":"posts",
		"title":"create",
		"date":"2024-12-01 00:00:00 +0000",
		"slug":"create",
		"ext":".md",
		"tags":[]
	},
	"id":"/posts/2024/12/02/test",
	"collection":"posts",
	"next":null,
	"output":null,
	"content":"# 测试\n\n目前还没有去看~~（或者说没找到好的）~~教程，现在正在瞎摸索中。\n\n先试试看，总觉得在这样下去都要自己写了。\n",
	"url":"/posts/2024/12/02/test.html",
	"draft":false,
	"categories":[],
	"layout":"posts",
	"title":"test",
	"date":"2024-12-02 00:00:00 +0000",
	"slug":"test",
	"ext":".md",
	"tags":[]
}
```

**第二篇**

```json
{
	"path":"_posts/2024-12-01-create.md",
	"relative_path":"_posts/2024-12-01-create.md",
	"excerpt":"<h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n",
	"previous":null,
	"id":"/posts/2024/12/01/create",
	"collection":"posts",
	"next":{
		"path":"_posts/2024-12-02-test.md",
		"relative_path":"_posts/2024-12-02-test.md",
		"excerpt":"<h1 id=\"测试\">测试</h1>\n\n",
		"previous":{
			"path":"_posts/2024-12-01-create.md",
			"relative_path":"_posts/2024-12-01-create.md",
			"excerpt":"<h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n",
			"previous":null,
			"id":"/posts/2024/12/01/create",
			"collection":"posts",
			"next":{
				"path":"_posts/2024-12-02-test.md",
				"relative_path":"_posts/2024-12-02-test.md",
				"id":"/posts/2024/12/02/test",
				"collection":"posts",
				"url":"/posts/2024/12/02/test.html",
				"draft":false,
				"categories":[],
				"layout":"posts",
				"title":"test",
				"date":"2024-12-02 00:00:00 +0000",
				"slug":"test",
				"ext":".md",
				"tags":[]
			},
			"output":"<!DOCTYPE html>\n<html>\n\t<head>\n\t\t<meta charset=\"UTF-8\" />\n\t\t<title>create | pskdje</title>\n\t\t<meta name=\"title\" content=\"create\" />\n\t\t<meta name=\"type\" content=\"post\" />\n\t\t<script src=\"/js/script.js\"></script>\n\t\t<link rel=\"stylesheet\" href=\"/assets/css/style.css\" />\n\t</head>\n\t<body>\n\t\t<main class=\"markdown-body\"><h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n<p>text text text</p>\n\n<p><em>abcdef</em></p>\n\n<p><strong>abcdef</strong></p>\n\n<p><strong><em>abcdef</em></strong></p>\n\n<div class=\"language-plaintext highlighter-rouge\"><div class=\"highlight\"><pre class=\"highlight\"><code>&lt;p&gt;code&lt;p&gt;\n</code></pre></div></div>\n\n<p>文本</p>\n</main>\n\t\t<div>上一篇<span>null</span>;下一篇<span>{\"path\":\"_posts/2024-12-02-test.md\",\"relative_path\":\"_posts/2024-12-02-test.md\",\"excerpt\":\"<h1 id=\\\"测试\\\">测试</h1>\\n\\n\",\"previous\":{\"path\":\"_posts/2024-12-01-create.md\",\"relative_path\":\"_posts/2024-12-01-create.md\",\"excerpt\":\"<h1 id=\\\"create-pskdjegithubio\\\">Create pskdje.github.io</h1>\\n\\n\",\"previous\":null,\"id\":\"/posts/2024/12/01/create\",\"collection\":\"posts\",\"next\":{\"path\":\"_posts/2024-12-02-test.md\",\"relative_path\":\"_posts/2024-12-02-test.md\",\"excerpt\":\"<h1 id=\\\"测试\\\">测试</h1>\\n\\n\",\"previous\":{\"path\":\"_posts/2024-12-01-create.md\",\"relative_path\":\"_posts/2024-12-01-create.md\",\"id\":\"/posts/2024/12/01/create\",\"collection\":\"posts\",\"url\":\"/posts/2024/12/01/create.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"create\",\"date\":\"2024-12-01 00:00:00 +0000\",\"slug\":\"create\",\"ext\":\".md\",\"tags\":[]},\"id\":\"/posts/2024/12/02/test\",\"collection\":\"posts\",\"next\":null,\"output\":null,\"content\":\"# 测试\\n\\n目前还没有去看~~（或者说没找到好的）~~教程，现在正在瞎摸索中。\\n\\n先试试看，总觉得在这样下去都要自己写了。\\n\",\"url\":\"/posts/2024/12/02/test.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"test\",\"date\":\"2024-12-02 00:00:00 +0000\",\"slug\":\"test\",\"ext\":\".md\",\"tags\":[]},\"output\":null,\"content\":\"<h1 id=\\\"create-pskdjegithubio\\\">Create pskdje.github.io</h1>\\n\\n<p>text text text</p>\\n\\n<p><em>abcdef</em></p>\\n\\n<p><strong>abcdef</strong></p>\\n\\n<p><strong><em>abcdef</em></strong></p>\\n\\n<div class=\\\"language-plaintext highlighter-rouge\\\"><div class=\\\"highlight\\\"><pre class=\\\"highlight\\\"><code>&lt;p&gt;code&lt;p&gt;\\n</code></pre></div></div>\\n\\n<p>文本</p>\\n\",\"url\":\"/posts/2024/12/01/create.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"create\",\"date\":\"2024-12-01 00:00:00 +0000\",\"slug\":\"create\",\"ext\":\".md\",\"tags\":[]},\"id\":\"/posts/2024/12/02/test\",\"collection\":\"posts\",\"next\":null,\"output\":null,\"content\":\"# 测试\\n\\n目前还没有去看~~（或者说没找到好的）~~教程，现在正在瞎摸索中。\\n\\n先试试看，总觉得在这样下去都要自己写了。\\n\",\"url\":\"/posts/2024/12/02/test.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"test\",\"date\":\"2024-12-02 00:00:00 +0000\",\"slug\":\"test\",\"ext\":\".md\",\"tags\":[]}</span></div>\n\t</body>\n</html>\n",
			"content":"<h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n<p>text text text</p>\n\n<p><em>abcdef</em></p>\n\n<p><strong>abcdef</strong></p>\n\n<p><strong><em>abcdef</em></strong></p>\n\n<div class=\"language-plaintext highlighter-rouge\"><div class=\"highlight\"><pre class=\"highlight\"><code>&lt;p&gt;code&lt;p&gt;\n</code></pre></div></div>\n\n<p>文本</p>\n",
			"url":"/posts/2024/12/01/create.html",
			"draft":false,
			"categories":[],
			"layout":"posts",
			"title":"create",
			"date":"2024-12-01 00:00:00 +0000",
			"slug":"create",
			"ext":".md",
			"tags":[]
		},
		"id":"/posts/2024/12/02/test",
		"collection":"posts",
		"next":null,
		"output":null,
		"content":"<h1 id=\"测试\">测试</h1>\n\n<p>目前还没有去看<del>（或者说没找到好的）</del>教程，现在正在瞎摸索中。</p>\n\n<p>先试试看，总觉得在这样下去都要自己写了。</p>\n",
		"url":"/posts/2024/12/02/test.html",
		"draft":false,
		"categories":[],
		"layout":"posts",
		"title":"test",
		"date":"2024-12-02 00:00:00 +0000",
		"slug":"test",
		"ext":".md",
		"tags":[]
	},
	"output":"<!DOCTYPE html>\n<html>\n\t<head>\n\t\t<meta charset=\"UTF-8\" />\n\t\t<title>create | pskdje</title>\n\t\t<meta name=\"title\" content=\"create\" />\n\t\t<meta name=\"type\" content=\"post\" />\n\t\t<script src=\"/js/script.js\"></script>\n\t\t<link rel=\"stylesheet\" href=\"/assets/css/style.css\" />\n\t</head>\n\t<body>\n\t\t<main class=\"markdown-body\"><h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n<p>text text text</p>\n\n<p><em>abcdef</em></p>\n\n<p><strong>abcdef</strong></p>\n\n<p><strong><em>abcdef</em></strong></p>\n\n<div class=\"language-plaintext highlighter-rouge\"><div class=\"highlight\"><pre class=\"highlight\"><code>&lt;p&gt;code&lt;p&gt;\n</code></pre></div></div>\n\n<p>文本</p>\n</main>\n\t\t<div>上一篇<span>null</span>;下一篇<span>{\"path\":\"_posts/2024-12-02-test.md\",\"relative_path\":\"_posts/2024-12-02-test.md\",\"excerpt\":\"<h1 id=\\\"测试\\\">测试</h1>\\n\\n\",\"previous\":{\"path\":\"_posts/2024-12-01-create.md\",\"relative_path\":\"_posts/2024-12-01-create.md\",\"excerpt\":\"<h1 id=\\\"create-pskdjegithubio\\\">Create pskdje.github.io</h1>\\n\\n\",\"previous\":null,\"id\":\"/posts/2024/12/01/create\",\"collection\":\"posts\",\"next\":{\"path\":\"_posts/2024-12-02-test.md\",\"relative_path\":\"_posts/2024-12-02-test.md\",\"excerpt\":\"<h1 id=\\\"测试\\\">测试</h1>\\n\\n\",\"previous\":{\"path\":\"_posts/2024-12-01-create.md\",\"relative_path\":\"_posts/2024-12-01-create.md\",\"id\":\"/posts/2024/12/01/create\",\"collection\":\"posts\",\"url\":\"/posts/2024/12/01/create.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"create\",\"date\":\"2024-12-01 00:00:00 +0000\",\"slug\":\"create\",\"ext\":\".md\",\"tags\":[]},\"id\":\"/posts/2024/12/02/test\",\"collection\":\"posts\",\"next\":null,\"output\":null,\"content\":\"# 测试\\n\\n目前还没有去看~~（或者说没找到好的）~~教程，现在正在瞎摸索中。\\n\\n先试试看，总觉得在这样下去都要自己写了。\\n\",\"url\":\"/posts/2024/12/02/test.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"test\",\"date\":\"2024-12-02 00:00:00 +0000\",\"slug\":\"test\",\"ext\":\".md\",\"tags\":[]},\"output\":null,\"content\":\"<h1 id=\\\"create-pskdjegithubio\\\">Create pskdje.github.io</h1>\\n\\n<p>text text text</p>\\n\\n<p><em>abcdef</em></p>\\n\\n<p><strong>abcdef</strong></p>\\n\\n<p><strong><em>abcdef</em></strong></p>\\n\\n<div class=\\\"language-plaintext highlighter-rouge\\\"><div class=\\\"highlight\\\"><pre class=\\\"highlight\\\"><code>&lt;p&gt;code&lt;p&gt;\\n</code></pre></div></div>\\n\\n<p>文本</p>\\n\",\"url\":\"/posts/2024/12/01/create.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"create\",\"date\":\"2024-12-01 00:00:00 +0000\",\"slug\":\"create\",\"ext\":\".md\",\"tags\":[]},\"id\":\"/posts/2024/12/02/test\",\"collection\":\"posts\",\"next\":null,\"output\":null,\"content\":\"# 测试\\n\\n目前还没有去看~~（或者说没找到好的）~~教程，现在正在瞎摸索中。\\n\\n先试试看，总觉得在这样下去都要自己写了。\\n\",\"url\":\"/posts/2024/12/02/test.html\",\"draft\":false,\"categories\":[],\"layout\":\"posts\",\"title\":\"test\",\"date\":\"2024-12-02 00:00:00 +0000\",\"slug\":\"test\",\"ext\":\".md\",\"tags\":[]}</span></div>\n\t</body>\n</html>\n",
	"content":"<h1 id=\"create-pskdjegithubio\">Create pskdje.github.io</h1>\n\n<p>text text text</p>\n\n<p><em>abcdef</em></p>\n\n<p><strong>abcdef</strong></p>\n\n<p><strong><em>abcdef</em></strong></p>\n\n<div class=\"language-plaintext highlighter-rouge\"><div class=\"highlight\"><pre class=\"highlight\"><code>&lt;p&gt;code&lt;p&gt;\n</code></pre></div></div>\n\n<p>文本</p>\n",
	"url":"/posts/2024/12/01/create.html",
	"draft":false,
	"categories":[],
	"layout":"posts",
	"title":"create",
	"date":"2024-12-01 00:00:00 +0000",
	"slug":"create",
	"ext":".md",
	"tags":[]
}
```
