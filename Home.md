variable "environment" {
  description = "The environment to deploy: prod or non-prod"
  type        = string
  default     = "non-prod"
}

variable "project_type" {
  description = "The type of project: internal or external"
  type        = string
  default     = "internal"
}

################################

resource "aws_eks_access_entry" "admin_access" {
  cluster_name = aws_eks_cluster.my_cluster.name
  username     = var.environment == "prod" ? "prod-admin" : "non-prod-admin"
  
  # Role condition based on both environment and project_type
  role_arn = var.environment == "prod" && var.project_type == "internal" ? 
    aws_iam_role.internal_prod_admin.arn :
  var.environment == "prod" && var.project_type == "external" ? 
    aws_iam_role.external_prod_admin.arn :
  var.environment == "non-prod" && var.project_type == "internal" ? 
    aws_iam_role.internal_nonprod_admin.arn :
    aws_iam_role.external_nonprod_admin.arn
  
  # Kubernetes groups can also be conditional
  groups = var.environment == "prod" ? ["system:masters"] : ["eks-users"]
}
###############################

resource "aws_iam_role" "internal_prod_admin" {
  name = "internal-prod-admin-role"
  assume_role_policy = data.aws_iam_policy_document.eks_assume_role_policy.json
}

resource "aws_iam_role" "external_prod_admin" {
  name = "external-prod-admin-role"
  assume_role_policy = data.aws_iam_policy_document.eks_assume_role_policy.json
}

resource "aws_iam_role" "internal_nonprod_admin" {
  name = "internal-nonprod-admin-role"
  assume_role_policy = data.aws_iam_policy_document.eks_assume_role_policy.json
}

resource "aws_iam_role" "external_nonprod_admin" {
  name = "external-nonprod-admin-role"
  assume_role_policy = data.aws_iam_policy_document.eks_assume_role_policy.json
}

# You can define attachments for the specific permissions if needed, like AdministratorAccess for prod and PowerUser for non-prod.
resource "aws_iam_role_policy_attachment" "internal_prod_attach" {
  role       = aws_iam_role.internal_prod_admin.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}

resource "aws_iam_role_policy_attachment" "external_prod_attach" {
  role       = aws_iam_role.external_prod_admin.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}

resource "aws_iam_role_policy_attachment" "internal_nonprod_attach" {
  role       = aws_iam_role.internal_nonprod_admin.name
  policy_arn = "arn:aws:iam::aws:policy/PowerUserAccess"
}

resource "aws_iam_role_policy_attachment" "external_nonprod_attach" {
  role       = aws_iam_role.external_nonprod_admin.name
  policy_arn = "arn:aws:iam::aws:policy/PowerUserAccess"
}


###############################
module "access_roles" {
  source       = "./path_to_eks_access_roles"
  environment  = var.environment
  project_type = var.project_type
}

resource "aws_eks_cluster" "my_cluster" {
  name     = "${var.environment}-${var.project_type}-eks-cluster"
  role_arn = module.access_roles.admin_access.role_arn
  # Other cluster configurations...
}



