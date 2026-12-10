<%*
    tp.hooks.on_all_templates_executed(async () => {
        try {
            const postType = await tp.system.suggester(["Blog Post", "Rant", "Ship Analysis"], ["blog", "rant", "ship"], true);
            const title = await tp.system.prompt("Enter a title", null, true);
            if (postType == "ship") var franchise = await tp.system.prompt("Enter a franchise", null, true);
            
            await app.fileManager.processFrontMatter(tp.config.target_file, (fm) => {
                fm["layout"] = `${postType}.html`;
                fm["title"] = title;
                fm["date"] = "";
                
                if (postType != "ship") fm["thumbnail"] = "";
                if (postType == "ship") {
                    fm["franchise"] = franchise;
                    fm["problematic"] = false;
                }
            });
        } catch (ex) {
            new Notice(`An error occurred: ${ex.message}`);
        }
    }); 
-%>

<!-- more -->