The administrative portion of EADitor should be closed off to non-authenticated users. We will want to create an new administrative group and user(s) that can access the /eaditor/admin portion of the application. The instructions follow Tomcat authentication.

## Create a Tomcat User for EADitor Admin
Edit `/var/lib/tomcat10/conf/tomcat-users.xml` and follow the commented out example in the file. Within the tomcat-users element, we want to create a new role `<role rolename="eaditor-admin"/>` and at least one new user with a matching role, e.g., `<user username="admin" password="" roles="eaditor-admin"/>`. By default, the passwords are stored in plain text within this file, but Tomcat authentication can be calibrated to use SHA-256 encoded passwords.

There may be multiple users belonging to the eaditor-admin group. This group has the authorization to create new projects in EADitor, associating other Tomcat groups with collection names in the eXist XML database. Typically, the group name should match the eXist-db collection name. If the EADitor installation is serving as a multi-institutional archival aggregation system, then it is recommended that the collection and group names correspond to institutional MARC code.

## Create additional project-based Tomcat users
Follow the directions above for creating new users and groups for each additional project in EADitor. For example, users with access to editing and publication for ANS-contributed finding aids in an archival consortium belong to the following Tomcat group and user: `<role rolename="nnan"/>` and `<user username="nnan-user" password="" roles="nnan"/>`.

After creating the user and role, save and exit the file and restart Tomcat for the changes to take effect: `sudo service tomcat10 restart`

## Restrict Access to /eaditor/admin in Orbeon
Now that we have created a new 'eaditor-admin' role in Tomcat, we can now restrict access to the administrative backend of EADitor through Orbeon's web.xml following the standard Tomcat protocol.

Edit `/var/lib/tomcat10/webapps/orbeon/WEB-INF/web.xml` and scroll to the bottom of the file. We will place authentication instructions above the session-config element. After saving web.xml, restart Tomcat.

    <security-constraint>
        <web-resource-collection>
            <web-resource-name>EADitor</web-resource-name>
            <url-pattern>/eaditor/admin/*</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>eaditor-admin</role-name>
            <role-name>other-project-roles</role-name>
        </auth-constraint>
    </security-constraint>
    <login-config>
        <auth-method>BASIC</auth-method>
    </login-config>
    <session-config>
        <session-timeout>720</session-timeout>
    </session-config>

In essence, this restricts anything in the /eaditor/admin/* namespace to an authenticated user from the eaditor-admin and other project Tomcat roles. The authentication method is BASIC (in contrast with FORM), so the login is performed through a browser popup window rather than a web page.

**Note** The XForms web form pages (admin and admin/import) do not function via Apache Proxypass, so you will have to access the administrative section through Orbeon directly at port 8080.

## FORM Authentication
By default, the BASIC authentication method is enabled in Orbeon, which means a simple, browser-based popup window will appear when attempting to access the Admin panel. This may be replaced with a login form page. The login and login-error pages are contained within the EADitor installation. The default `login-config` may be replaced with the following:

    <login-config>
            <auth-method>FORM</auth-method>
            <form-login-config>
                    <form-login-page>/eaditor/login</form-login-page>
                    <form-error-page>/eaditor/login-failed</form-error-page>
            </form-login-config>
    </login-config>

The /eaditor/login and /eaditor/login-failed paths above are defined in the EADitor Page Flow Controller (page-flow.xml) in the root installation directory.