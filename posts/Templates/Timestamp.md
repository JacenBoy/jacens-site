<%*
    tp.hooks.on_all_templates_executed(async () => {
        const date = tp.date.now("YYYY-MM-DDTHH:mm:ssZ"); 
        await app.fileManager.processFrontMatter(tp.config.target_file, (fm) => {
            fm["date"] = date;
        }); 
    }); 
-%>