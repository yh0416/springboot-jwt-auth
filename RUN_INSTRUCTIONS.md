# How to Run the Spring Boot Application

## Option 1: Install Maven (Recommended)

1. **Download Maven:**
   - Visit: https://maven.apache.org/download.cgi
   - Download `apache-maven-3.9.5-bin.zip` (or latest version)
   - Extract to a folder (e.g., `C:\Program Files\Apache\maven`)

2. **Set Environment Variables:**
   - Add `MAVEN_HOME` = `C:\Program Files\Apache\maven` (or your path)
   - Add `%MAVEN_HOME%\bin` to your `PATH` environment variable

3. **Verify Installation:**
   ```powershell
   mvn --version
   ```

4. **Build and Run:**
   ```powershell
   mvn clean install
   mvn spring-boot:run
   ```

## Option 2: Use IntelliJ IDEA or Eclipse

Both IDEs have built-in Maven support:

1. **IntelliJ IDEA:**
   - Open the project folder
   - Wait for Maven to sync dependencies
   - Right-click `DemoApplication.java` → Run

2. **Eclipse:**
   - Import as Maven project
   - Right-click project → Run As → Spring Boot App

## Option 3: Build JAR and Run Directly

If Maven is installed:

```powershell
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

## Testing the Application

Once running on port 8080:

1. **Login to get JWT token:**
   ```powershell
   $response = Invoke-WebRequest -Uri "http://localhost:8080/auth/login" -Method POST -ContentType "application/json" -Body '{"username":"test","password":"123456"}'
   $token = ($response.Content | ConvertFrom-Json).token
   ```

2. **Access protected endpoint:**
   ```powershell
   Invoke-WebRequest -Uri "http://localhost:8080/hello" -Headers @{Authorization="Bearer $token"}
   ```

## Troubleshooting

- **Port 8080 already in use:** Change port in `application.yml`
- **Network issues downloading dependencies:** Check firewall/proxy settings
- **Java version:** Ensure Java 17+ is installed (`java -version`)

