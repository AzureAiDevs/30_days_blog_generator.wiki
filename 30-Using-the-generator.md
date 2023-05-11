# Using the generator

## Workflow

1. Clone the 30_days_blog_generator repo
1. Update the blog.yaml file with the new blog campaign name. For example, 2023-swa and update the daily blog metadata.
1. Run the generator.py script to generate the blog posts.
   1. If the daily blog content folder doesn't exists, the generator will create a empty folder structure ready for the content authors to update.
   1. The generator will create the Docusaurus blog post structure for each daily blog post.

## Usage

Run the generator.py script to generate the blog posts. It will create a folder for each day in the output directory.

1. The generator will validate the blog.yaml file and will fail if the file is not valid.
1. Pass the generator the path to the Docusaurus website folder and the content folder name.

    - -w is the path to the Docusaurus website folder. For example, /Users/dave/GitHub/AzureAiDevelopers/hub/website
    - -c is the content folder name. For example, 2023-aia

1. Blog items are stored in the `website/<content_name>` folder.
1. Blog item banners are stored in the `website/static/img/<content_name>` folder.

```bash
python3 generator.py -w "/Users/dave/GitHub/AzureAiDevelopers/hub/website" -c "2023-aia"
```

<!-- ### Optional parameters


If you wish to update a blog item, then specify the folder name defined in the blogs.yaml file.

```bash
python3 generator.py -f "2023-04-04-openai-playground"
``` -->


<!-- ### Convert Blog.yaml to JSON

```bash
python3 -c 'import sys, oyaml as yaml, json; json.dump (yaml.load (sys.stdin, Loader=yaml.Loader), sys.stdout, indent=4)' < blog.yaml > tweets.json
``` -->

## Understanding the blog.yaml file

The blog.yaml file is used to configure the structure and the metadata of the blog posts. You'll find the blog.yaml file in the root of the project.

The following sections describe the blog.yaml file.

### Global metadata

| Property          | Description                                                                                                                                                                |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name              | The name of the blog campaign. For example, `30DaysOfAzureAI`                                                                                                              |
| static_img_folder | This is the path to the Docusaurus static images folder.                                                                                                                   |
| static_img_path   | This is the url path used when sharing daily banner posts on social media. For example, https://raw.githubusercontent.com/AzureAiDevs/hub/main/website/static/img/2023-aia |
| daily_blog_url    | The URL to the daily blog posts. The url is used when sharing blogs via social media. For example, https://azureaidevs.github.io/hub/2023-aia                              |
| social_tags       | The social tags for the blog campaign. For example, `30DaysOfAzureAI`                                                                                                      |

### Daily blog metadata

| Property    | Description  |
| ----------- | ---------- |
| folder      | The folder name for the daily blog post. For example, `2023-04-03-azure-openai-services`. The folder name must start with a date in `YYYY-MM-DD` format followed by the name of descriptive name of the folder. The date in the folder name is used as the blog post date by Docusaurus.|
| visible     | Set to `true` to generate the daily blog post.|
| emoji       | The emoji for the daily blog post. For example, `🏁` |
| audience    | The audience for the daily blog post. For example, `Azure AI Developers` |
| title       | The title for the daily blog post. For example, `Unleash the power of Azure OpenAI` |
| description | The description for the daily blog post. For example, `Unleashing the power of AI with Azure OpenAI: A simple guide to get started` |
| authors     | The authors for the daily blog post. For example, `[Meer]`. You can specify more than one author, for example, `[Meer, Dave] |
| keywords    | Keywords serve two purposes. Firstly the keywords are will generate metadata used by search engines. Secondly, the keywords are the filename of images in the `assets/icons` folder that will be added to the daily post banner. The daily banner builder expects to find a matching .png file for each of the keywords listed. The image files should be 130px in height. See [Azure Service Icons](#azure-service-icons).   |
| tags        | The tags for the daily blog post. For example, `[azure-ai, azure-open-ai, 30-days-of-azure-ai]` |
| social_tag  | The social tag for the daily blog post. For example, `AzureOpenAI` |
| canonical   | The canonical URL for the daily blog post. For example, `https://techcommunity.microsoft.com/t5/fasttrack-for-azure/unleashing-the-power-of-ai-with-azure-openai-a-simple-guide-to/ba-p/3725706?WT.mc_id=aiml-89446-dglover` |
| tweet       | The tweet for the daily blog post. For example, `Unleashing the power of AI with Azure OpenAI! Data Scientists, ML, MLOps Engineers, or App Developers, this for you. We'll cover large-scale generative AI models, code generation, and DALL-E 2` |
