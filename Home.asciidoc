# Define a local variable to set IAM role name based on environment and organization code

locals {
  eks_role_name = (
    var.environment == "prod" && var.organization_code == "ORG123" ? "eks-cluster-access-prod-ORG123" :
    var.environment == "prod" && var.organization_code == "ORG456" ? "eks-cluster-access-prod-ORG456" :
    var.environment != "prod" && var.organization_code == "ORG123" ? "eks-cluster-access-nonprod-ORG123" :
    var.environment != "prod" && var.organization_code == "ORG456" ? "eks-cluster-access-nonprod-ORG456" :
    "eks-cluster-access-default"  # Fallback role name if no match
  )
}

# Fetch the IAM Role based on the predefined role name
data "aws_iam_role" "eks_cluster_access_role" {
  name = local.eks_role_name
}

# Define EKS AccessEntry Resource for Production
resource "aws_eks_access_entry" "eks_access_prod" {
  count = var.environment == "prod" ? 1 : 0  # Only applies for production environment

  cluster_name = aws_eks_cluster.eks_cluster.name
  role_arn     = data.aws_iam_role.eks_cluster_access_role.arn
  access_level = "cluster-admin"  # Grant full cluster-admin access in prod
}

# Define EKS AccessEntry Resource for Non-Production
resource "aws_eks_access_entry" "eks_access_nonprod" {
  count = var.environment != "prod" ? 1 : 0  # Applies to non-production environments

  cluster_name = aws_eks_cluster.eks_cluster.name
  role_arn     = data.aws_iam_role.eks_cluster_access_role.arn
  access_level = "read-only"  # Assign a limited access level in non-prod
}

# Optional: Kubernetes Cluster Role Binding for Production
resource "kubernetes_cluster_role_binding" "cluster_admin_binding_prod" {
  count = var.environment == "prod" && (var.organization_code == "ORG123" || var.organization_code == "ORG456") ? 1 : 0

  metadata {
    name = "cluster-admin-binding-prod-${var.organization_code}"
  }

  role_ref {
    api_group = "rbac.authorization.k8s.io"
    kind      = "ClusterRole"
    name      = "cluster-admin"
  }

  subject {
    kind      = "User"
    name      = data.aws_iam_role.eks_cluster_access_role.arn
    api_group = "rbac.authorization.k8s.io"
  }
}

# Optional: Kubernetes Cluster Role Binding for Non-Production
resource "kubernetes_cluster_role_binding" "cluster_readonly_binding_nonprod" {
  count = var.environment != "prod" && (var.organization_code == "ORG123" || var.organization_code == "ORG456") ? 1 : 0

  metadata {
    name = "readonly-binding-nonprod-${var.organization_code}"
  }

  role_ref {
    api_group = "rbac.authorization.k8s.io"
    kind      = "ClusterRole"
    name      = "view"  # Assigns read-only view permissions for non-prod
  }

  subject {
    kind      = "User"
    name      = data.aws_iam_role.eks_cluster_access_role.arn
    api_group = "rbac.authorization.k8s.io"
  }
}
