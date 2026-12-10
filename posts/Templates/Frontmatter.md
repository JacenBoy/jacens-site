<%* const postType = await tp.system.suggester(["Blog Post", "Rant", "Ship Analysis"], ["blog", "rant", "ship"]); -%>
---
layout: <% postType %>.html
title: ""
date: <% tp.date.now("YYYY-MM-DDTHH:mm:ssZ") %>
<%* if (postType != "ship") { -%>
thumbnail: ""
<%* } -%>
<%* if (postType == "ship") { -%>
franchise: ""
problematic: false
<%* } -%>
---
