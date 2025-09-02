# 📘 Understanding `context.xml` in Java (Tomcat)

## 1. What is `context.xml`?
- A **Tomcat configuration file** that defines settings for a specific web application’s **context**.
- A *context* = a single web application inside the container.
- Locations:
  - `META-INF/context.xml` → inside WAR file (app-specific).
  - `$CATALINA_BASE/conf/context.xml` → global defaults.
  - `$CATALINA_BASE/conf/[engine]/[host]/context.xml.default` → per-host defaults.

---

## 2. Common Uses
1. **Database Connection (JNDI DataSource)**
   ```xml
   <Context>
       <Resource name="jdbc/MyDB"
                 auth="Container"
                 type="javax.sql.DataSource"
                 maxTotal="20"
                 maxIdle="10"
                 maxWaitMillis="-1"
                 username="dbuser"
                 password="dbpassword"
                 driverClassName="com.mysql.cj.jdbc.Driver"
                 url="jdbc:mysql://localhost:3306/mydatabase"/>
   </Context>
   ```

## 2. Session Management
```xml
<Context>
    <Manager pathname="SESSIONS.ser"/>
</Context>
```
## 3. App Parameters
```xml
<Context>
    <Parameter name="configFile" value="/WEB-INF/config.properties" override="false"/>
</Context>
```

## 4. Resource Links
```xml
<Context>
    <ResourceLink name="jdbc/SharedDB"
                  global="jdbc/MyDB"
                  type="javax.sql.DataSource"/>
</Context>
```
## 3. Environment Variables in context.xml
Using <Environment>
```xml
<Context>
    <Environment name="app.mode"
                 value="production"
                 type="java.lang.String"
                 override="true"/>
</Context>
```
### Access in Java:
```java
Context envContext = (Context) new InitialContext().lookup("java:comp/env");
String appMode = (String) envContext.lookup("app.mode");
```

### Using System Environment Vars

i. Set OS env vars:
```bash
export DB_USER=myuser
export DB_PASS=mypass
```

ii. Pass to Tomcat in setenv.sh:
```bash
CATALINA_OPTS="$CATALINA_OPTS -Ddb.user=$DB_USER -Ddb.pass=$DB_PASS"
```

iii. Reference in context.xml:
```xml
<Resource name="jdbc/MyDB"
          auth="Container"
          type="javax.sql.DataSource"
          username="${db.user}"
          password="${db.pass}"
          driverClassName="com.mysql.cj.jdbc.Driver"
          url="jdbc:mysql://localhost:3306/mydb"/>
```

### 4. Meaning of override

override="false" (default) → container wins, web.xml cannot override.

override="true" → app wins, web.xml can override.

Example:

context.xml:
```xml
<Environment name="app.mode"
             value="production"
             type="java.lang.String"
             override="false"/>
```

web.xml:
```xml
<env-entry>
    <env-entry-name>app.mode</env-entry-name>
    <env-entry-type>java.lang.String</env-entry-type>
    <env-entry-value>development</env-entry-value>
</env-entry>
```

If override="false" → stays production.

If override="true" → changes to development.

### 5. Container-Level vs Deployment Descriptor

Container Level:

Config managed by the server admin.

Examples: server.xml, context.xml.

Affects how apps run in the container.

**Deployment Descriptor:**

Config inside the app (WEB-INF/web.xml).

Controlled by developers.

Defines servlets, filters, security, env entries.

**Interaction:**

context.xml sets container defaults.

web.xml can override only if _override="true"_.

### 6. Real-World Example
Database Connection

- context.xml:
```xml
<Resource name="jdbc/MyDB"
          auth="Container"
          type="javax.sql.DataSource"
          username="prod_user"
          password="prod_pass"
          url="jdbc:mysql://prod-server:3306/proddb"
          override="false"/>
```

- web.xml:
```xml
<env-entry>
    <env-entry-name>jdbc/MyDB</env-entry-name>
    <env-entry-type>javax.sql.DataSource</env-entry-type>
    <env-entry-value>jdbc:mysql://localhost:3306/devdb</env-entry-value>
</env-entry>
```

If override="false" → connects to proddb.

If override="true" → connects to devdb.

**App Mode**

- context.xml:

<Environment name="app.mode"
             value="production"
             type="java.lang.String"
             override="true"/>


- web.xml:
```xml
<env-entry>
    <env-entry-name>app.mode</env-entry-name>
    <env-entry-type>java.lang.String</env-entry-type>
    <env-entry-value>development</env-entry-value>
</env-entry>
```

If override="true" → app runs in development mode.

If override="false" → app stays in production mode.

### ✅ Key Takeaways

**Container-level configs** (context.xml) → controlled by admins.

**Deployment descriptor** (web.xml) → controlled by developers.

**override="true|false"** → decides who wins when both define the same entry.

Use environment variables for flexible, secure, environment-specific configuration.


---