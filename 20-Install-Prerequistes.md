# Install prerequisites

Tested on:

- macOS (Venture)
- Windows 11 on Intel and Windows 11 on ARM
- Ubuntu 20.04/22.04 on Intel and ARM.

1. Clone the 30_days_blog_generator repo `git clone git clone https://github.com/AzureAiDevs/30_days_blog_generator.git`
2. Delete the .git folder, and then git initialize the folder. `rm -rf .git` then `git init`
3. Install the latest release of Python. At the time of writing, this was Python 3.11.3.
4. Pip install the requirements.txt file.

  ```bash
  pip3 install -r requirements.txt
  ```