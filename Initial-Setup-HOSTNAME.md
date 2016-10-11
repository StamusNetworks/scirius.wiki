During Scirius install you will be asked at some point to put in a hostname. The default is SELKS.

If you do decide to change your hostname you must then go to scirius -> suricata -> edit and change the first field NAME to match your hostname.

Please note, that the name of the Suricata (scirius -> suricata -> edit) must be equal to the host key present in Elasticsearch events. Otherwise the visualizations wont show any data in scirius.