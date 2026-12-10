<%*
    tp.hooks.on_all_templates_executed(async () => {
        try {
            let postPath, title;
            const date = tp.date.now("YYYY-MM-DDTHH:mm:ssZ");
            const filenameDate = tp.date.now("YYYYMMDD");
            
            await app.fileManager.processFrontMatter(tp.config.target_file, (fm) => {
                if (fm["layout"] == "blog.html") postPath = "/blog";
                else if (fm["layout"] == "rant.html") postPath = "/rants";
                else if (fm["layout"] == "ship.html") postPath = "/ships";
                else throw new Error("post type is invalid");
                
                fm["date"] = date;
                
                if (fm["layout"] == "ship.html") title = tp.file.title;
                else title = `${filenameDate}-${tp.file.title}`;
            });
            
            await tp.file.move(`${postPath}/${title}`);
        } catch (ex) {
            new Notice(`An error occurred: ${ex.message}`);
        }
    }); 
-%>