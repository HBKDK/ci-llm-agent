# 🚀 K8s 배포 가이드

## 📋 배포 순서

### 1️⃣ Secrets 및 ConfigMap 생성

```bash
# ConfigMap 수정
# k8s/secrets.yaml 파일에서 다음 값들을 실제 값으로 변경:
# - base-url: K8s 노드 IP:NodePort
# - llm-webhook-url: 로컬 PC IP를 실제 IP로 변경

# Secrets 생성
kubectl apply -f k8s/secrets.yaml
```

### 2️⃣ PostgreSQL 배포

```bash
kubectl apply -f k8s/postgres.yaml

# PostgreSQL 준비 확인
kubectl wait --for=condition=ready pod -l app=postgres --timeout=120s
```

### 3️⃣ 로컬 LLM 서버 실행

```bash
# 로컬 PC에서 LLM 서버 실행
python local_llm_server.py

# 서버가 http://localhost:5678 에서 실행됨
```

### 4️⃣ ConfigMap 업데이트

```bash
# secrets.yaml에서 llm-webhook-url 수정
# YOUR_LOCAL_PC_IP를 실제 로컬 PC IP로 변경 후:
kubectl apply -f k8s/secrets.yaml
kubectl rollout restart deployment/ci-error-agent
```

### 5️⃣ CI Error Agent 배포

```bash
# Docker 이미지 빌드 및 푸시
docker build -t ci-error-agent:latest .
docker tag ci-error-agent:latest your-registry/ci-error-agent:latest
docker push your-registry/ci-error-agent:latest

# K8s 배포
kubectl apply -f k8s/deployment.yaml

# 배포 확인
kubectl get pods -l app=ci-error-agent
```

### 6️⃣ 배포 확인

```bash
# 모든 Pod 확인
kubectl get pods

# 로그 확인
kubectl logs -f deployment/ci-error-agent

# 서비스 확인
kubectl get svc

# PVC 확인
kubectl get pvc
```

## 🔧 설정 파일 수정

### k8s/secrets.yaml
```yaml
# 실제 환경에 맞게 수정
stringData:
  # PostgreSQL 비밀번호
  username: postgres
  password: "CHANGE_THIS_PASSWORD"
  
  # JWT Secret (긴 랜덤 문자열)
  jwt-secret-key: "CHANGE_THIS_TO_LONG_RANDOM_STRING"

# ConfigMap 수정
data:
  base-url: "http://10.0.0.100:30800"  # K8s 노드 IP:NodePort
  llm-webhook-url: "http://YOUR_LOCAL_PC_IP:5678/webhook/llm-analyze"
  llm-timeout-seconds: "30"
```


## 🌐 외부 접근 설정 (선택사항)

### Ingress 설정
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ci-error-agent-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  rules:
  - host: ci-agent.your-company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ci-error-agent-service
            port:
              number: 8000
  tls:
  - hosts:
    - ci-agent.your-company.com
    secretName: ci-agent-tls
```

## 🔍 모니터링

### 헬스 체크
```bash
kubectl exec -it deployment/ci-error-agent -- curl http://localhost:8000/health
```

### DB 연결 확인
```bash
kubectl exec -it deployment/postgres -- psql -U postgres -d ci_agent -c "SELECT COUNT(*) FROM knowledge_base;"
```

### 승인 대기 목록 확인
```bash
kubectl exec -it deployment/ci-error-agent -- curl http://localhost:8000/pending/list
```

## 🔌 CI 시스템 연동 예시

### HTML 이메일 템플릿

CI에서 분석 결과를 받아 이메일로 발송하는 HTML 예시:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; background: #f5f5f5; }
        .container { max-width: 800px; margin: 20px auto; background: white; padding: 30px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .header { background: #4caf50; color: white; padding: 20px; border-radius: 5px; margin-bottom: 20px; }
        .badge { display: inline-block; padding: 5px 10px; border-radius: 3px; font-size: 12px; }
        .badge-success { background: #4caf50; color: white; }
        .badge-warning { background: #ff9800; color: white; }
        .badge-info { background: #2196f3; color: white; }
        .content { margin: 20px 0; }
        .button { display: inline-block; padding: 12px 24px; background: #4caf50; color: white; text-decoration: none; border-radius: 5px; margin: 10px 5px; }
        .button-secondary { background: #2196f3; }
        .analysis { background: #f9f9f9; padding: 15px; border-left: 4px solid #2196f3; margin: 15px 0; white-space: pre-wrap; }
        .symptoms { background: #fff3cd; padding: 10px; border-left: 4px solid #ffc107; margin: 10px 0; }
        .footer { margin-top: 30px; padding-top: 20px; border-top: 1px solid #ddd; color: #666; font-size: 12px; }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🔍 CI 오류 분석 결과</h1>
            <p>빌드 번호: {{build_number}}</p>
        </div>
        
        <div class="content">
            <h2>📋 분석 요약</h2>
            <p><strong>저장소:</strong> {{repository}}</p>
            <p><strong>Job:</strong> {{job_name}}</p>
            <p><strong>오류 유형:</strong> <span class="badge badge-info">{{error_type}}</span></p>
            <p><strong>신뢰도:</strong> {{confidence}} <span class="badge {{confidence_class}}">{{confidence_label}}</span></p>
        </div>
        
        <div class="content">
            <h2>🎯 추출된 증상</h2>
            <div class="symptoms">
                {{#each symptoms}}
                <p>• {{this}}</p>
                {{/each}}
            </div>
        </div>
        
        <div class="content">
            <h2>💡 해결책 제안</h2>
            <div class="analysis">{{analysis}}</div>
        </div>
        
        {{#if approve_token}}
        <div class="content">
            <h2>✅ KB 저장 승인</h2>
            <p>이 분석 결과를 Knowledge Base에 저장하고 싶다면:</p>
            <a href="{{approval_url}}" class="button">✅ 바로 저장</a>
            <a href="{{modify_url}}" class="button button-secondary">✏️ 수정 후 저장</a>
        </div>
        {{/if}}
        
        <div class="footer">
            <p>CI Error Analysis Agent v2.0</p>
            <p>Analysis ID: {{analysis_id}}</p>
        </div>
    </div>
</body>
</html>
```

### CI 시스템 코드 예시 (Python)

```python
import requests
from typing import Dict, Any

def analyze_ci_error_and_send_email(
    ci_log: str,
    repository: str,
    job_name: str,
    build_number: int,
    to_email: str
) -> Dict[str, Any]:
    """
    CI 오류를 분석하고 결과를 이메일로 발송
    """
    # 1. K8s App에 분석 요청
    response = requests.post(
        "http://10.0.0.100:30800/analyze",
        json={
            "ci_log": ci_log,
            "repository": repository,
            "job_name": job_name,
            "build_number": build_number
        },
        timeout=60
    )
    response.raise_for_status()
    result = response.json()
    
    # 2. 분석 결과로 이메일 HTML 생성
    html_email = create_email_html(result)
    
    # 3. 이메일 발송 (SMTP 또는 이메일 서비스 사용)
    send_email(
        to=to_email,
        subject=f"CI 오류 분석: {result['error_type']} - Build #{build_number}",
        html_body=html_email
    )
    
    return result


def create_email_html(result: Dict[str, Any]) -> str:
    """분석 결과로 HTML 이메일 생성"""
    confidence_class = "badge-success" if result['confidence'] >= 0.8 else "badge-warning"
    confidence_label = "높음" if result['confidence'] >= 0.8 else "보통"
    
    symptoms_html = "\n".join([f"<p>• {s}</p>" for s in result['symptoms']])
    
    html = f"""
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <style>
        body {{ font-family: Arial, sans-serif; line-height: 1.6; background: #f5f5f5; }}
        .container {{ max-width: 800px; margin: 20px auto; background: white; padding: 30px; border-radius: 10px; }}
        .header {{ background: #4caf50; color: white; padding: 20px; border-radius: 5px; }}
        .badge {{ display: inline-block; padding: 5px 10px; border-radius: 3px; }}
        .badge-success {{ background: #4caf50; color: white; }}
        .badge-warning {{ background: #ff9800; color: white; }}
        .badge-info {{ background: #2196f3; color: white; }}
        .analysis {{ background: #f9f9f9; padding: 15px; border-left: 4px solid #2196f3; white-space: pre-wrap; }}
        .symptoms {{ background: #fff3cd; padding: 10px; border-left: 4px solid #ffc107; }}
        .button {{ display: inline-block; padding: 12px 24px; background: #4caf50; color: white; text-decoration: none; border-radius: 5px; margin: 5px; }}
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🔍 CI 오류 분석 결과</h1>
        </div>
        
        <div>
            <h2>📋 분석 요약</h2>
            <p><strong>오류 유형:</strong> <span class="badge badge-info">{result['error_type']}</span></p>
            <p><strong>신뢰도:</strong> {result['confidence']:.2f} <span class="badge {confidence_class}">{confidence_label}</span></p>
        </div>
        
        <div>
            <h2>🎯 증상</h2>
            <div class="symptoms">
                {symptoms_html}
            </div>
        </div>
        
        <div>
            <h2>💡 해결책 제안</h2>
            <div class="analysis">{result['analysis']}</div>
        </div>
    """
    
    if result.get('approval_url'):
        html += f"""
        <div>
            <h2>✅ KB 저장</h2>
            <a href="{result['approval_url']}" class="button">✅ 바로 저장</a>
            <a href="{result['modify_url']}" class="button" style="background: #2196f3;">✏️ 수정 후 저장</a>
        </div>
        """
    
    html += """
    </div>
</body>
</html>
    """
    
    return html

# 사용 예시
if __name__ == "__main__":
    ci_log = """
    tasking compiler error: undefined reference to 'main' function
    /usr/bin/ld: main.o: in function `_start':
    undefined reference to `main'
    """
    
    result = analyze_ci_error_and_send_email(
        ci_log=ci_log,
        repository="ecu-firmware",
        job_name="Build-Firmware",
        build_number=12345,
        to_email="developer@company.com"
    )
    
    print(f"분석 완료: {result['analysis_id']}")
    print(f"신뢰도: {result['confidence']}")
```

## 🛠️ 트러블슈팅

### Pod가 시작하지 않는 경우
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### DB 연결 오류
```bash
# PostgreSQL 상태 확인
kubectl get pods -l app=postgres

# DB 로그 확인
kubectl logs deployment/postgres
```

### 이메일 전송 실패
```bash
# SMTP 설정 확인
kubectl get configmap app-config -o yaml

# Secret 확인
kubectl get secret smtp-secret -o yaml
```

## 📊 운영 팁

### 정기 백업
```bash
# 매일 자동 백업 (CronJob)
kubectl create cronjob kb-backup \
  --schedule="0 0 * * *" \
  --image=ci-error-agent:latest \
  -- python -c "from ci_error_agent import CIErrorAgent; CIErrorAgent().export_kb('/app/data/backup.json')"
```

### 로그 회전
```bash
# 오래된 분석 이력 정리 (예: 90일 이상)
kubectl exec -it deployment/postgres -- psql -U postgres -d ci_agent -c \
  "DELETE FROM analysis_history WHERE created_at < NOW() - INTERVAL '90 days';"
```

### 승인 대기 정리
```bash
# 만료된 승인 대기 항목 정리
kubectl exec -it deployment/postgres -- psql -U postgres -d ci_agent -c \
  "UPDATE pending_approvals SET approval_status='expired' WHERE token_expires_at < NOW() AND approval_status='pending';"
```

이제 **K8s 환경에서 완전히 자동화된 CI 오류 분석 시스템**을 배포할 수 있습니다! 🚗✨

