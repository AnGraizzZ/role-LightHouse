Role LightHouse
=========

роль для дз


Role Variables
--------------
lighthouse_dir: расположение программы
lighthouse_url: ссылка на репозиторий

Dependencies
------------

```yaml
   ---
     - src: git@github.com:AnGraizzZ/ansible-role-unzip.git
    scm: git
    version: "0.0.1"
    name: unzip 

  - src: git@github.com:AnGraizzZ/role-nginx.git
    scm: git
    version: "0.0.1"
    name: nginx
   ```

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
        - unzip
        - LightHouse
        - nginx

License
-------

BSD

Author Information
------------------


Чепелев Павел Владимирович, часть домашнего задания