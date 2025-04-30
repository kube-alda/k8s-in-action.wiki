<p><strong>서비스 어카운트란?</strong></p>
<ul>
<li>사용자는 SSO 사용해야 되는지만 파드는 서비스 어카운트라는 메커니즘을 사용</li>
<li>서비스 어카운트는 쿠버네티스 클러스터 내에서 파드(Pod)가 API 서버와 안전하게 통신할 수 있도록 인증 정보를 제공하는 계정
<ul>
<li>파드에서 실행되는 애플리케이션이 API 서버에 접근할 때 사용</li>
<li>사용자가 아닌 애플리케이션(아이덴티티) 식별</li>
</ul>
</li>
</ul>
<p><strong>서비스 어카운트의 동작 방식</strong></p>
<ul>
<li>모든 파드는 기본적으로 하나의 서비스 어카운트와 연계됨</li>
<li>서비스 어카운트의 인증 토큰(JWT)은 아래 파일로 내부에 마운트됨
<ul>
<li><strong><code>/var/run/secrets/kubernetes.io/serviceaccount/token</code></strong></li>
</ul>
</li>
<li>서비스 어카운트의 사용자 이름 형식
<ul>
<li><strong><code>system:serviceaccount:&lt;namespace&gt;:&lt;service account name&gt;</code></strong></li>
</ul>
</li>
<li>동작 방식
<ul>
<li>Application(token) → API 서버 요청 → 인증 플러그인 검증 (서비스 어카운트 사용자이름 확인) → API 서버 권한 확인 (서비스어카운트 권한)</li>
</ul>
</li>
</ul>
<p><strong>서비스 어카운트 리소스</strong></p>
<ul>
<li>파드는 하나의 서비스와 연계되지만 같은 서비스어카운트 사용 가능</li>
<li>같은 네임스페이스의 서비스어카우트만 같이 사용</li>
<li>파드에 서비스어카운트를 지정하지 않으면 해당 네임스페이스의 default 로 할당됨</li>
<li>서비스어카운트가 요청한 작업(조회, 생성 등)에 대한 권한이 있는지 검사해 허용 또는 거부를 결정하고 파드별로 수행 가능한 작업과 접근 가능한 리소스를 효과적으로 통제</li>
<li>파드 생성 시 서비스어카운트를 설정해야 하며 나중에 변경 불가</li>
</ul>

![iScreen Shoter - Google Chrome - 250421165436](https://github.com/user-attachments/assets/5ddf1065-2251-4b84-885a-989e5191f34d)

<p>역할 기반 액세스 제어로 클러스터 보안</p>
<ul>
<li>
<p>클러스터에서는 RBAC(Role-Based Access Control)가 표준으로 사용</p>
</li>
<li>
<p>RBAC는 쿠버네티스에서 권한이 없는 사용자가 클러스터의 상태를 조회하거나 수정하지 못하도록 제한하는 표준 인가(Authorization) 방식</p>
</li>
<li>
<p>사용자가 액션을 수행 여부를 사용자 Role 기반으로 사용</p>
</li>
<li>
<p>get, list, watch, create, update, patch, delete 권한 부여 가능</p>
</li>
<li>
<p>yaml 파일 설정방법</p>
</li>
</ul>
![1234](https://github.com/user-attachments/assets/1025a129-bc7b-48c9-b844-da94801af6ea)




구분 | 서비스어카운트 (ServiceAccount) | RBAC (Role-Based Access Control)
-- | -- | --
정의 | 쿠버네티스 내에서 파드 등 애플리케이션이 API 서버와 통신할 때 사용하는 인증 주체 | 쿠버네티스 리소스에 대한 접근 권한을 역할(Role) 기반으로 제어하는 인가(Authorization) 시스템
주요 역할 | 인증만 담당 | 어떤 작업을 할 수 있는지 결정 (권한부여)
사용 대상 | 주로 파드, 컨테이너 등 애플리케이션 | 사용자, 그룹, 서비스어카운트 등 모든 주체
구성 방법 | kubectl create serviceaccount 등으로 생성 | Role, RoleBinding, ClusterRole, ClusterRoleBinding 등 리소스 정의


<ul>
<li><strong>Role/RoleBinding</strong>:
<ul>
<li>네임스페이스 단위의 세밀한 권한 제어</li>
<li>팀별, 프로젝트별로 리소스 접근을 분리하고 싶을 때</li>
</ul>
</li>
<li><strong>ClusterRole/ClusterRoleBinding</strong>:
<ul>
<li>클러스터 전체 리소스(노드 등) 관리 권한 부여</li>
<li>여러 네임스페이스에 동일한 권한이 필요할 때(예: 모니터링, 로깅 시스템 등 공통 서비스 계정)</li>
<li>클러스터 관리자, 운영팀 등에게 광범위한 권한 부여</li>
</ul>
</li>
</ul>
<!-- notionvc: b02bbde8-53ca-4606-bca2-8fd799da85a5 -->

============서비스 어카운트 생성============= 
system:serviceaccount:dev:my-app-sa

============RBAC 롤 바인딩================
RBAC
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-rolebinding
  namespace: dev
subjects:
- kind: ServiceAccount
  name: my-app-sa
  namespace: dev
roleRef:
  kind: Role
  name: my-role
  apiGroup: rbac.authorization.k8s.io
  
  ==============Role 정의===============
  apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-role
  namespace: dev
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]

