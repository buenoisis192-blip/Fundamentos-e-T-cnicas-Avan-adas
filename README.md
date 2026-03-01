# Fundamentos-e-T-cnicas-Avan-adas
def mostrar_menu():
    print("\n===== SISTEMA DE NOTAS =====")
    print("1 - Adicionar nota")
    print("2 - Mostrar notas")
    print("3 - Calcular média")
    print("4 - Mostrar maior e menor nota")
    print("5 - Sair")


def adicionar_nota(lista_notas):
    try:
        nota = float(input("Digite a nota: "))
        if 0 <= nota <= 10:
            lista_notas.append(nota)
            print("Nota adicionada com sucesso!")
        else:
            print("A nota deve estar entre 0 e 10.")
    except ValueError:
        print("Digite um número válido.")


def mostrar_notas(lista_notas):
    if len(lista_notas) == 0:
        print("Nenhuma nota cadastrada.")
    else:
        print("Notas cadastradas:", lista_notas)


def calcular_media(lista_notas):
    if len(lista_notas) == 0:
        print("Nenhuma nota para calcular média.")
    else:
        media = sum(lista_notas) / len(lista_notas)
        print(f"Média da turma: {media:.2f}")


def maior_menor(lista_notas):
    if len(lista_notas) == 0:
        print("Nenhuma nota cadastrada.")
    else:
        print("Maior nota:", max(lista_notas))
        print("Menor nota:", min(lista_notas))


def main():
    notas = []
    
    while True:
        mostrar_menu()
        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            adicionar_nota(notas)
        elif opcao == "2":
            mostrar_notas(notas)
        elif opcao == "3":
            calcular_media(notas)
        elif opcao == "4":
            maior_menor(notas)
        elif opcao == "5":
            print("Encerrando o sistema...")
            break
        else:
            print("Opção inválida.")


if __name__ == "__main__":
    main()
