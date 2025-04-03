<html><head></head><body><h1>Incident Response Planning</h1>
<p>A robust incident response plan is critical to managing security breaches effectively. This guide covers comprehensive incident response planning for web applications, focusing on preparation, detection, containment, eradication, recovery, and lessons learned.</p>
<h2>Incident Response Framework</h2>
<h3>NIST Incident Response Lifecycle</h3>
<p>The NIST SP 800-61 framework provides a structured approach to incident response with four main phases:</p>
<ol>
<li><strong>Preparation</strong> - Develop and document security policies, response procedures, and controls</li>
<li><strong>Detection &amp; Analysis</strong> - Identify and investigate suspicious activities</li>
<li><strong>Containment, Eradication &amp; Recovery</strong> - Limit damage, eliminate threat presence, restore systems</li>
<li><strong>Post-Incident Activity</strong> - Document findings, improve processes, strengthen controls</li>
</ol>
<h2>1. Preparation Phase</h2>
<h3>Incident Response Team Structure</h3>

Role | Responsibilities | Personnel
-- | -- | --
Incident Response Manager | Oversees response process, coordinates team activities | Security Manager or CISO
Technical Lead | Directs technical investigation and remediation | Senior Security Engineer
Security Analysts | Perform investigation and remediation activities | Security Team Members
Communications Lead | Handles internal/external communications | PR or Communications Director
Legal Counsel | Advises on legal obligations and liabilities | In-house or External Counsel
Executive Sponsor | Makes high-level decisions, approves resources | CIO/CTO/CEO


<h2>2. Detection &amp; Analysis Phase</h2>
<h3>Detection Sources and Monitoring</h3>
<ol>
<li>
<p><strong>Log Sources to Monitor</strong>:</p>
<ul>
<li>Web application logs</li>
<li>Network traffic logs</li>
<li>Database audit logs</li>
<li>Authentication logs</li>
<li>API access logs</li>
<li>System logs</li>
<li>Cloud platform logs</li>
<li>WAF alerts</li>
</ul>
</li>
<li>
<p><strong>SIEM Implementation</strong>:</p>
</li>
</ol>
<pre><code class="language-yaml"># Example ELK Stack Configuration (elasticsearch.yml)
xpack.security.enabled: true
xpack.monitoring.enabled: true
xpack.watcher.enabled: true

# Example Alert Rule (Watcher)
{
  "trigger": {
    "schedule": {
      "interval": "5m"
    }
  },
  "input": {
    "search": {
      "request": {
        "indices": ["web-logs-*"],
        "body": {
          "query": {
            "bool": {
              "must": [
                {"match": {"response_code": 403}},
                {"range": {"@timestamp": {"gte": "now-5m"}}}
              ]
            }
          },
          "size": 0,
          "aggs": {
            "ips": {
              "terms": {"field": "client_ip"},
              "aggs": {
                "paths": {"terms": {"field": "uri_path"}}
              }
            }
          }
        }
      }
    }
  },
  "condition": {
    "script": {
      "source": "return ctx.payload.aggregations.ips.buckets.any(bucket -&gt; bucket.doc_count &gt; 20)"
    }
  },
  "actions": {
    "notify_security": {
      "webhook": {
        "scheme": "https",
        "host": "alerts.example.com",
        "port": 443,
        "method": "post",
        "path": "/api/security_alerts",
        "body": "{ \"alert\": \"Potential brute force attack detected from multiple IPs\" }"
      }
    }
  }
}
</code></pre>
<ol start="3">
<li><strong>Detection Examples</strong>:</li>
</ol>
<p>Example suspicious patterns in Apache logs:</p>
<pre><code># SQL Injection attempt
192.168.1.100 - - [10/Apr/2023:13:45:15 +0000] "GET /search?q=test'%20OR%201=1-- HTTP/1.1" 200 1453

# Path traversal attempt
192.168.1.101 - - [10/Apr/2023:14:22:43 +0000] "GET /download?file=../../../etc/passwd HTTP/1.1" 403 291

# XSS attempt
192.168.1.102 - - [10/Apr/2023:15:10:22 +0000] "POST /comment HTTP/1.1" 200 342
POST data: comment=&lt;script&gt;alert(document.cookie)&lt;/script&gt;
</code></pre>
<h3>Initial Assessment Process</h3>
<ol>
<li>**Triage</li>
</ol></body></html>