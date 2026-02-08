# Plano Geral do Projeto (CRM SaaS Automovel)

Objetivo: criar um CRM SaaS multi-empresa para retalho automovel
(BMW e MINI em Portugal), com seguranca real via Supabase (RLS).

## 1) Fundacao tecnica
- Next.js (App Router) + TypeScript
- Supabase (PostgreSQL + Auth + RLS)
- GitHub para versionamento
- Vercel para deploy

## 2) Modelo de dados (multi-tenant)
- Todas as tabelas terao company_id
- Tabelas principais: companies, company_members, leads, deals, etc.
- Soft delete e indices para performance

## 3) Seguranca e permissoes
- Roles por empresa: admin, manager, user
- RLS no Supabase usando auth.uid() e company_members

## 4) Funcionalidades principais
- Funil de vendas (Kanban) baseado em deals
- Calendario integrado (test drives, follow-ups, visitas)
- Registo de atividades (auditoria)
- Notas e historico por lead/deal

## 5) Dashboard e metas
- KPIs por empresa e por vendedor
- Metas mensais por vendedor (vendas, propostas, test drives)

## 6) Mobile/Tablet (showroom)
- UI com cartoes grandes e botoes grandes
- Alternativa ao drag & drop: botao "Mover para..."

## 7) GDPR basico
- Consentimento em leads
- Exportacao e anonimizado
- Registo de acessos e alteracoes

## 8) Deploy
- Variaveis de ambiente (.env.local e Vercel)
- Deploy continuo via GitHub + Vercel
