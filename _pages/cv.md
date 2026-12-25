---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/pdf/cv-jul26.pdf # swap this path when you upload a new CV
---

<p><a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener">Download the PDF</a></p>

<object data="{{ page.cv_pdf | relative_url }}#view=FitH" type="application/pdf" style="width: 100%; height: 90vh; border: 1px solid var(--global-divider-color);">
  <p>Your browser can't display the PDF here. <a href="{{ page.cv_pdf | relative_url }}">Open the CV</a> instead.</p>
</object>
