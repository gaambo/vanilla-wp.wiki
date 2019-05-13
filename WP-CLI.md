This boilerplate contains a [WP CLI](https://wp-cli.org) container to run commands against the WordPress installation. 

You can run one-off commands like this: 
`docker-compose -f ./docker-compose.development.yml run --rm wpcli --info`

For easier handling there are shell (*nix) and batch (Windows) scripts in the build directory to call WP CLI directly: 

Windows: `.\build\wpcli.bat core download --path='./public'`   
Shell: Windows: `.\build\wpcli.sh core download --path='./public'` 