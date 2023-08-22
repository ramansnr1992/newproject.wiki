<dependencies>
    <!-- Spring Boot Web and RestTemplate -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Jira REST API Client -->
    <dependency>
        <groupId>com.atlassian.jira</groupId>
        <artifactId>jira-rest-java-client-api</artifactId>
        <version>5.2.0</version>
    </dependency>
</dependencies>

-----------------

application.properties - Configure your Jira base URL.
properties
Copy code
jira.base.url=https://your-jira-instance-url

------------------------

Configuration class - Set up the RestTemplate bean and Jira API configuration.
java
Copy code
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class JiraApiConfig {

    @Value("${jira.base.url}")
    private String jiraBaseUrl;

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    public String getJiraBaseUrl() {
        return jiraBaseUrl;
    }
}

---------------

JiraService class - Implement the service that interacts with Jira's REST API.
java
Copy code
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;

@Service
public class JiraService {

    private final RestTemplate restTemplate;
    private final String jiraBaseUrl;

    @Autowired
    public JiraService(RestTemplate restTemplate, JiraApiConfig jiraApiConfig) {
        this.restTemplate = restTemplate;
        this.jiraBaseUrl = jiraApiConfig.getJiraBaseUrl();
    }

    public void createIssue(String projectKey, String summary, String description) {
        String apiUrl = jiraBaseUrl + "/rest/api/2/issue/";

        String requestBody = "{"
            + "\"fields\": {"
            + "\"project\": {\"key\": \"" + projectKey + "\"},"
            + "\"summary\": \"" + summary + "\","
            + "\"description\": \"" + description + "\","
            + "\"issuetype\": {\"name\": \"Task\"}"
            + "}"
            + "}";

        restTemplate.postForEntity(apiUrl, requestBody, String.class);
    }
}

-------------
RestController - Create a controller to handle incoming requests.
java
Copy code
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class IssueController {

    private final JiraService jiraService;

    @Autowired
    public IssueController(JiraService jiraService) {
        this.jiraService = jiraService;
    }

    @PostMapping("/create-issue")
    public void createIssue(@RequestBody IssueRequest issueRequest) {
        jiraService.createIssue(issueRequest.getProjectKey(), issueRequest.getSummary(), issueRequest.getDescription());
    }
}

IssueRequest class - Create a class to represent the issue creation request.
java
Copy code
public class IssueRequest {
    private String projectKey;
    private String summary;
    private String description;

    // getters and setters
}