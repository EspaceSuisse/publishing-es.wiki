## Imager X Transformation

**No uploaded image is displayed directly on the frontend**

All images are Transformed via [Imager X Plugin](https://imager-x.spacecat.ninja/) [Named Transformations](https://imager-x.spacecat.ninja/usage/named-transforms.html)

In the Config folder there are transformation definitions: [imager-x-transformations.php](https://github.com/EspaceSuisse/publishing-es/blob/main/config/imager-x-transforms.php).

Example Transformation:
```
'articleStarterImg' => [
        'displayName' => 'Article Aufmacherbild',
        'transforms' => [
            ['width' => 1920, 'ratio' => 16 / 9, 'device' => 'desktop'],
            ['width' => 1080, 'ratio' => 4 / 5, 'device' => 'mobile'],
        ],
        'defaults' => [
            'format' => 'avif'
        ],
    ],
```
## Image Macro

All image fields are passed into a [Image Macro](https://github.com/EspaceSuisse/publishing-es/blob/main/templates/_macros/macroImage.twig) and then called at the appropriate places.

```
{% macro articleImage(handleParam, transformKey, paramClass) %}

    {# Define variable #}
    {% set altText = handleParam.fPlainTextI18nMultiline %}
    {% set imgTitle = handleParam.title %}
    {% set imgphotographer = handleParam.fPlainTxt %}

    {# look up table which matches with the named transform device handle #}
    {% set deviceMap = ['desktop', 'mobile'] %}

    {# Construct the filename pattern #}
    {% set filenamePattern = imgTitle | ascii  ~ '-' ~ transformKey ~ '-EspaceSuisse' ~ '-{fullname|shorthash}.{extension}' %}

    {# Use transformKey variable instead of hardcoded value #}
    {% set transformedImages = craft.imagerx.transformImage(handleParam, transformKey, {
        filenamePattern: filenamePattern
    }) %}

    <picture class="{{ paramClass ? paramClass : 'imgItem'}}">
        {% for img in transformedImages %}
        {# Force mobile to be first in the loop #}
        {% set device = deviceMap[loop.index0] %}
            {% if device == 'mobile' %}
                <source srcset="{{ img.url }}" media="(max-width: 1080px)">
            {% else %}
                <source srcset="{{ img.url }}" media="(min-width: 1081px)">
            {% endif %}
        {% endfor %}
        <img src="{{ transformedImages[0].url }}" alt="{{ altText }}" title="{{ imgTitle }}, {{ imgphotographer }}">
    </picture>

{% endmacro %}
```

## Calling the Macro

Example of how to call the [macro and pass the appropriate parameters:](https://github.com/EspaceSuisse/publishing-es/blob/main/templates/_components/cellImg.twig) 



```
{% import '_macros/macroImage' as macro %}

{% set image = block.fArticleImgI18n.all() %}

{% for asset in image %}
    <div class="articleImg">
        {{ macro.articleImage(asset, 'articleImage', 'imgArticle') }}
    </div>
{% endfor %}
```