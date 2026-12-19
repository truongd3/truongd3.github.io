---
layout: page
title: Vaccine Fairness & Equity
description: A Flask app deployed by Docker on IBM Cloud supports vaccine allocation analysis for 127 health services across New Jersey
img: assets/img/projects/vaccine.png
redirect: https://www.youtube.com/watch?v=NqpXDhtwrMk
importance: 3
category: work
---


{% raw %}

```go
promptPrefix := "Given a Python code snippet. Extract a list of libraries that are used in the code:\n```python\n"
	promptSuffix := "\n```\nList the libraries in a comma-separated format. If parent and child libraries are used, only list the parent library. Only list the libraries, do not provide any additional information."
	prompt := promptPrefix + string(fileBytes) + promptSuffix

	result, err := client.Models.GenerateContent(
		ctx,
		"gemini-2.0-flash",
		genai.Text(prompt),
		nil,
	)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(result.Text())
```

{% endraw %}
