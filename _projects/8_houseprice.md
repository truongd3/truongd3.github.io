---
layout: page
title: House Price Prediction
description: Interpretable Gradient Boosting - Real Estate House Price Prediction
img: assets/img/projects/houseprice.png
redirect: https://www.youtube.com/watch?v=kqs3AWT9IWE
importance: 3
category: work
---


{% raw %}

```python
import shap # to perform the SHAP interpretation

# Calculate SHAP values for a single feature
explainer = shap.LinearExplainer(model, X_train)
shap_values = explainer.shap_values(X_test)

shap.initjs()
shap.summary_plot(shap_values, X_test, plot_type="dot")
```

{% endraw %}
