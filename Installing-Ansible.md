# Installing ansible
1. To check ansible install
`rpm -q ansible`

2. To check the directory of ansible install
`which ansible`

3. To list down the modules of ansible modules
`ansible-doc -l`

4.
`ansible`

5.
`ansible .`

6. To install ansible
`yum install ansible`

7. To check the version of ansible
`ansible --version`

8. To setup ansible for localhost
`ansible -m setup localhost | grep ansible_python_version`