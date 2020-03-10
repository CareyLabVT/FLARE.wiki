```yaml
flare-logger-interface-campbell:
  datalogger:
    port                  : tty1
    baud-rate             : 9600
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan

flare-external-driver-interface-noaa:
  noaa:
    server                : noaa.com
    coordinate:
      - [29.6516, -82.3248]
      - [37.2296, -80.4139]
      - [43.0731, -89.4012]

flare-git-server:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan

flare-git-push:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
    remote:
      server              : github.com
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      private-ssh-key     : /home/vd/.ssh/id_rsa

flare-visualization-pdfplots:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      file:
        - input.csv
        - status.csv
    remote:
      server              : github.com
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      private-ssh-key     : /home/vd/.ssh/id_rsa

flare-model-run-enkf-glm:
  git:
    local:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
    workspace:
      server              : 127.0.0.1
      repository          : CareyLabVT/SCCData.git
      branch              : workspace
      user                : vahid-dan
    remote:
      server              : github.com
      repository          : CareyLabVT/SCCData.git
      branch              : master
      user                : vahid-dan
      private-ssh-key     : /home/vd/.ssh/id_rsa  
```