# Testing use_template

    Code
      readLines(config_file_path)
    Output
       [1] "---"                                     
       [2] "metadata:"                               
       [3] "  path: !expr withr::local_tempdir()"    
       [4] ""                                        
       [5] "datasources:"                            
       [6] "  - name: \"folder\""                    
       [7] "    backend:"                            
       [8] "      type: \"connector::connector_fs\"" 
       [9] "      path: \"{metadata.path}\""         
      [10] "  - name: \"database\""                  
      [11] "    backend:"                            
      [12] "      type: \"connector::connector_dbi\""
      [13] "      drv: \"RSQLite::SQLite()\""        
      [14] "      dbname: \":memory:\""              

