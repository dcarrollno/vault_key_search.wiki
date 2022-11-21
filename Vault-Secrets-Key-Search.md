# Vault Secrets Key Search

## Introduction
If you manage a large Vault instance you know how over time you can lose track of key paths within your secrets module, especially in a cloud environment where automation and distributed teams are creating, deleting and updating Vault keys and values. When I wanted to update an API key for one of our apps I thought I knew the only place where we stored that key but boy was I wrong. It turns out we had that key also defined in secrets for multiple GCP projects, environments and more. 

Vault Key Search is a simple Python program you can keep in your home dir and execute to quickly search all Vault keys by simple term. For example, if you wanted to search the term "api" this program will find all secrets and their paths containing that phrase. To use this there are simple requirements:

* Export your VAULT_ADDR and VAULT_TOKEN variables which you likely already have if you work with Vault. 
* Pip install the module requirements

## When you first run the searcher the backgrounded indexer will call out to Vault and begin building a local cached index of your Vault keys, saving it to a Python Shelve db file. That file is then searchable from your program for lightning fast results and you can search as many times as you want, hitting the local cache. Each time you start the program a new index will be built and updated. 

## Future Enhancements
It would be great to expand this to include other backends to search. For example we store many of our helm values in Vault under /helm, separate from our /secrets store. 

If you found this useful, let me know. 


