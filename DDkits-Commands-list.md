```
List of commands after 'ddk <option>':
        docker  - Mac users can start their docker by using this command
        -h       - Show command list
        who      - Show all details about your site
        go       - Start or check your DDKits working or not
        stop     - ACtivate default VM
        del      - Remove DDKits VM and go back to default
        clean    - Clean undefined or unused Volumes and images
        rmn      - Clean <none> extra images and containers
        fix      - Fix DDKits containers in full for any problem
        start    - Start new your ddkits setup process 'this command must be in your project folder'
        prod     - Start production installation   // available with DDKits PRO only
            **************************
        // Database with DDkits
        db-import - Direct import DB into your Database
              ex. ddk db-import FILE_NAME.sql
        db-export - Direct export DB into your Database
              ex. ddk db-export FILE_NAME.sql
            **************************
        update  - Update your ddkits setup process 'this command must be in your project folder'
            **************************
        rebuild - Update your ddkits rebuild and build your project images and containers
                process 'this command must be in your project folder'
            **************************
        i       - Show all your docker images
        c       - Show all your docker containers
        r       - Docker run
        rm      - Remove your compose extra unused containers or containers with error
            **************************
        rm all  - Restore docker images and containers
                                'Important this command removes all your containers and images'
            **************************
        test  - CI/CD php lint checking all PHP files without vendors for a secure deployment
            **************************
    List of commands after 'ddk<option>':
        ri      remove an image from docker images
        rc      remove a container from docker containers
            **************************
    Docker special commands
      new
           c       Create a container from an image ex. ( ddk new c ddkits/lamp:7)
           run     Docker exec the new container ex. ( ddk new run 5d05535340b8 /bin/bash )
    Containers DNS:
             **************************
    Kubernetes special commands
            kube   Start Kube and start the UI with Token

            **************************

    Jenkins     http://jenkins.YOUR_DOMAIN.ddkits.site
    SOLR     http://solr.YOUR_DOMAIN.ddkits.site
    PhpMyAdmin     http://admin.YOUR_DOMAIN.ddkits.site
    MariaDB       ddkc-SiteName-db 
    PostgreSQL    ddkc-SiteName-pstgdb 
    Redis         ddkc-SiteName-cache

            **************************
    DDKits v4.322

```