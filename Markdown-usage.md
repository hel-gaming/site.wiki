To let django parse text as markdown you to do 2 things

1. Activate the markdown code in the corresponding template: {% load markdown_deux_tags %}
2. Everything that has to be parsed as markdown should be followed and marked with |markdown .

Here is an example from flatpages:
    {% extends "base.html" %}
    {% load markdown_deux_tags %}

    {% block content %}
        <h2>{{ flatpage.title }}</h2>
        <p> {{ flatpage.content|markdown }}</p>
    {% endblock %}

For more infos on the markdown **parsing** please check the README of [django-markdown-deux](https://github.com/trentm/django-markdown-deux)


To add markdown-wysiwyg editors to other areas than the flatpages admin area defer to [django-markdown](https://github.com/klen/django_markdown)